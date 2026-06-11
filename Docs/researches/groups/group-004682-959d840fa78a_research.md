## `sources/bpf-next/virt/kvm/guest_memfd.c`
Implements KVM guest memory file support: a pseudo-filesystem-backed `guest_memfd` object whose inode models underlying guest-private/shared storage and whose per-open `struct gmem_file` tracks one VM view plus memslot bindings. Core paths are creation (`kvm_gmem_create()` / `__kvm_gmem_create()`), bind/unbind (`kvm_gmem_bind()`, `kvm_gmem_unbind()`), page acquisition (`kvm_gmem_get_folio()`, `kvm_gmem_get_pfn()`), invalidation around hole-punch/error/remove, and optional populate/mmap support behind config knobs.

Important state is split between `struct gmem_inode` (`policy`, `gmem_file_list`, `flags`) and `struct gmem_file` (`kvm`, `bindings` xarray). Integration points are KVM MMU invalidation (`kvm_mmu_invalidate_begin/end`, `kvm_mmu_unmap_gfn_range`, remote TLB flush), VFS/pseudo-fs plumbing, NUMA shared policy APIs, and arch hooks such as `kvm_arch_gmem_prepare()`, `kvm_arch_gmem_invalidate()`, `kvm_arch_gmem_prepare/populate`.

Risks and study points: binding lifetime is subtle and relies on `slots_lock`, invalidate locks, `get_file_active()`, and RCU-like file ref semantics to avoid races with close/unbind; huge folios are mostly not supported yet despite some forward-looking alignment logic; user mappings are allowed only for `GUEST_MEMFD_FLAG_INIT_SHARED`, and poisoned/error folios deliberately invalidate SPTEs without truncating storage so later access policy is deferred to KVM/userspace.

## `sources/bpf-next/virt/kvm/irqchip.c`
Provides common in-kernel IRQ routing and injection helpers. Main entry points are route lookup (`kvm_irq_map_gsi()`, `kvm_irq_map_chip_pin()`), userspace MSI injection (`kvm_send_userspace_msi()`), interrupt delivery (`kvm_set_irq()`), and routing table lifecycle (`kvm_init_irq_routing()`, `kvm_set_irq_routing()`, `kvm_free_irq_routing()`).

The file centers on `struct kvm_irq_routing_table`: per-GSI hlist maps plus reverse `chip[irqchip][pin]` lookup. Concurrency uses SRCU for readers and `irq_lock` + RCU replacement for updates, with arch extension hooks `kvm_arch_irq_routing_update()` and `kvm_arch_can_set_irq_routing()`.

Risk/study notes: `kvm_set_irq_routing()` mutates via full table replacement, so error handling/free paths matter; `setup_routing_entry()` forbids duplicate same-chip mappings and non-irqchip fanout patterns; `kvm_set_irq()` aggregates per-route return values but silently ignores negative route handlers, so behavior depends on route callback implementations elsewhere.

## `sources/bpf-next/virt/kvm/kvm_main.c`
This is the central KVM core: VM/vCPU/device fd lifecycle, memslot management, MMU notifier integration, guest memory access helpers, dirty logging, stats/debugfs, ioctl dispatch, I/O bus routing, halt polling, preemption hooks, and optional hardware virtualization enable/disable orchestration. It is the integration hub for almost every subsystem exposed through `/dev/kvm`, VM fds, vCPU fds, and KVM pseudo-devices.

Key subsystems/symbols include VM creation/destruction (`kvm_create_vm()`, `kvm_destroy_vm()`), memslot update machinery (`kvm_set_memory_region()`, `kvm_set_memslot()`, `kvm_swap_active_memslots()`), MMU notifier invalidation (`kvm_mmu_notifier_*`, `kvm_handle_hva_range()`), PFN/HVA translation (`hva_to_pfn()`, `kvm_follow_pfn()`, guest read/write helpers), vCPU run/ioctls (`kvm_vcpu_ioctl()`), device ioctls, stats/debugfs, and module init/exit (`kvm_init()`, `kvm_exit()`). It depends on `kvm_mm.h`, arch callbacks throughout, SRCU/RCU, MMU notifier APIs, debugfs, anon inodes, dirty-ring support, guest_memfd, VFIO bridge, and optional config blocks like `CONFIG_KVM_GENERIC_MEMORY_ATTRIBUTES`, `CONFIG_KVM_GUEST_MEMFD`, `CONFIG_KVM_GENERIC_HARDWARE_ENABLING`.

Major risk areas are lock ordering and lifetime rules: `kvm->lock -> slots_lock -> irq_lock`, plus `slots_arch_lock`, `mmu_lock`, SRCU grace periods, memslot generation invariants, and invalidate begin/end balancing. Study the memslot invalidation dance first, then the MMU notifier path, then guest PFN acquisition and dirty logging; many helpers are safe only under specific lock/RCU/refcount conditions and encode ABI behavior for numerous ioctls.

## `sources/bpf-next/virt/kvm/kvm_mm.h`
Common KVM MM header that abstracts MMU lock type and exposes PFN-follow / guest_memfd hooks. The main data structure is `struct kvm_follow_pfn`, which carries slot/gfn/HVA plus GUP behavior (`flags`, `pin`, `map_writable`, `refcounted_page`) into `hva_to_pfn()`.

It conditionally defines `KVM_MMU_LOCK*` macros for rwlock-vs-spinlock arch differences, stubs/declares PFN cache invalidation helpers, and gates guest_memfd APIs behind `CONFIG_KVM_GUEST_MEMFD`. Integration role is to keep common code in `kvm_main.c`, `guest_memfd.c`, and `pfncache.c` free of direct `#ifdef` branching.

Study note: the header shows which KVM MM interfaces are intended to be cross-file stable; the `kvm_follow_pfn` comments explain a lot of the safety model around pinning versus temporary refcounting.

## `sources/bpf-next/virt/kvm/pfncache.c`
Implements `gfn_to_pfn_cache`, a cache for GPA/HVA to PFN plus optional kernel mapping, with MMU notifier-driven invalidation. Core operations are invalidate-start scanning (`gfn_to_pfn_cache_invalidate_start()`), validation (`kvm_gpc_check()`), refresh/activation (`kvm_gpc_refresh()`, `kvm_gpc_activate()`, `kvm_gpc_activate_hva()`), and teardown (`kvm_gpc_deactivate()`).

The design tracks both address translation state (`gpa`, `uhva`, `generation`, `memslot`) and resolved PFN/mapping state (`pfn`, `khva`, `valid`, `active`), protected by `gpc->lock` plus a higher-level `refresh_lock`. It integrates directly with `kvm_main.c` MMU invalidation sequencing through `mn_active_invalidate_count` and `mmu_invalidate_seq`.

Risk/study notes: refresh intentionally drops locks while doing GUP/kmap/memremap and must then detect notifier races with `mmu_notifier_retry_cache()`; only single-page spans are valid; activation order matters because the cache must be on `kvm->gpc_list` before a PFN mapping becomes valid.

## `sources/bpf-next/virt/kvm/vfio.c`
Implements the KVM-side VFIO pseudo-device (`KVM_DEV_TYPE_VFIO`) that associates VFIO group/device files with a VM and tracks DMA coherency state. Main flows are device creation (`kvm_vfio_create()`), VFIO fd add/remove (`kvm_vfio_file_add()`, `kvm_vfio_file_del()`), attribute dispatch (`kvm_vfio_set_attr()`, `kvm_vfio_has_attr()`), and final cleanup (`kvm_vfio_release()`).

It resolves VFIO functions at runtime via `symbol_get()` (`vfio_file_set_kvm`, `vfio_file_enforced_coherent`, `vfio_file_is_valid`, and optionally `vfio_file_iommu_group`), which decouples from VFIO build/link presence. Integration role is bridging KVM device ioctls to VFIO registration and, on `CONFIG_SPAPR_TCE_IOMMU`, attaching/releasing IOMMU groups for sPAPR TCE.

Risk/study notes: coherency is recomputed across all attached files after every add/remove because domains may be shared; lifetime mixes file refs, KVM device refs, and optional iommu_group refs; runtime `symbol_get()` failure degrades functionality silently into “unsupported/invalid” behavior.

## `sources/bpf-next/virt/kvm/vfio.h`
Tiny config gate for VFIO bridge initialization. It exports `kvm_vfio_ops_init()` / `kvm_vfio_ops_exit()` when `CONFIG_KVM_VFIO` is enabled and otherwise provides no-op inline stubs.

Integration role is keeping `kvm_main.c` unconditional around VFIO init/exit. Study note: this header shows VFIO support is optional and intentionally non-fatal to core KVM init.

## `sources/bpf-next/virt/lib/Kconfig`
Defines only `CONFIG_IRQ_BYPASS_MANAGER` as a tristate. This is the build/config switch for the generic IRQ bypass utility used by virtualization paths that want direct producer/consumer interrupt linkage.

Risk/study note: there are no dependencies or help text here, so dependency/selection rules must live elsewhere.

## `sources/bpf-next/virt/lib/Makefile`
Simple build glue: `irqbypass.o` is compiled when `CONFIG_IRQ_BYPASS_MANAGER` is enabled. Integration role is tying the library object into `virt/lib`.

Study note: this file confirms `irqbypass.c` is intended as reusable infrastructure, not KVM-specific code.

## `sources/bpf-next/virt/lib/irqbypass.c`
Implements a generic IRQ bypass manager that pairs one producer and one consumer keyed by `eventfd` pointer value. Registration APIs (`irq_bypass_register_producer/consumer`) insert into xarrays, auto-connect matching endpoints through `__connect()`, and unregister paths disconnect and erase.

Important behavior: connection sequencing stops both sides, calls producer/consumer add hooks, then restarts both; `producer->consumer` and `consumer->producer` are assigned only on success. Integration dependencies are `linux/irqbypass.h`, xarray, mutex locking, and consumer/producer callback contracts.

Risk/study notes: keying by raw `eventfd_ctx *` is simple but makes identity entirely pointer-based; only one producer and one consumer can occupy a given key; callback error handling is asymmetric and must be understood if producer/consumer implementations have side effects.

## `sources/bpftool/.github/dependabot.yml`
Configures Dependabot only for GitHub Actions, scanning the repository root weekly against branch `main` and prefixing commits with `ci:`. Integration role is CI dependency maintenance, not runtime/build logic.

Risk/study note: it will not track Docker/base images or other ecosystems; updates are intentionally limited to workflow action pins.

## `sources/bpftool/.github/workflows/build.yaml`
Primary bpftool CI build workflow for pull requests touching docs/include/libbpf/src and pushes to `main`. It tests multiple build modes on Ubuntu 22.04 and 24.04: default LLVM disassembler, explicit `LLVM=1`, fallback to `libbfd`, static build, and docs generation, with feature assertions via `bpftool -p version | jq`.

Important dependencies are pinned action SHAs, Ubuntu apt packages, preinstalled clang/LLVM with `update-alternatives`, and runtime smoke tests of the produced binary. Risks: strong distro/version assumptions, hardcoded special-case static linking for Ubuntu 24.04, and CI validates presence of `.llvm`/`.skeletons` or `.libbfd` feature flags as part of ABI/build expectations.

## `sources/bpftool/.github/workflows/docker.yaml`
Builds/tests the bpftool Docker image on PRs and builds/pushes multi-arch images on branch/tag pushes. PR mode performs functional container tests (`version`, `prog`, `map`) and Dockerfile linting; non-PR mode logs into GHCR, computes metadata, and pushes `linux/amd64,linux/arm64` images with GHA cache.

Integration role is packaging/distribution validation for container consumers. Risks/study notes: runs privileged containers against host PID namespace for smoke tests, depends on pinned Docker action SHAs, and tag publishing is branch/tag-trigger sensitive via metadata-action rules.

## `sources/bpftool/.github/workflows/lint-commits.yaml`
PR-only workflow that enforces commit subject conventions. It fetches PR base/head through GitHub API, then scans `git log` and allows either `ci:`/`mirror:` prefixes or a special sync window delimited by exact start/end marker subjects.

Its integration role is repository hygiene around mirrored kernel-sync history. Risks: correctness depends on GitHub API availability, exact marker strings, and shell parsing; a typo in sync markers or unusual commit history shape will fail CI.

## `sources/bpftool/.github/workflows/lint-shell.yaml`
Runs ShellCheck on `scripts/**` for PRs touching scripts/workflow and pushes to `main`. It is a narrow lint workflow with pinned checkout and shellcheck actions.

Study note: scope is intentionally limited to `./scripts`, so shell embedded in workflows/Dockerfile is not covered here.

## `sources/bpftool/.github/workflows/release.yaml`
Tag/manual-dispatch release workflow that validates tags, builds static bpftool binaries for `amd64` and `arm64`, uploads artifacts, packages source with submodules, and drafts a GitHub release. Builds use a pinned LLVM 15 binary distribution, native static build on amd64, and QEMU+Docker emulated build for arm64.

Integration role is official release artifact generation. Risks/study notes: many hardcoded external dependencies (LLVM URL, Ubuntu 22.04, Docker/QEMU, artifact action versions), manual dispatch requires the tag already exist, and static-link success is part of the contract via `ldd` “not a dynamic executable” checks.

## `sources/bpftool/.github/workflows/static-build.yaml`
Dedicated CI workflow for a static LLVM-based bpftool build on Ubuntu 22.04. It downloads a prebuilt LLVM 15 toolchain, builds with `EXTRA_LDFLAGS=-static`, and verifies `Usage`, `.llvm` feature presence, and static linkage.

This is narrower than `build.yaml` and acts as a focused regression guard for static toolchain packaging. Risk: pinned external LLVM release URL/version is a single point of failure.

## `sources/bpftool/include/linux/bitops.h`
Minimal compatibility header defining `BITS_PER_LONG` from `__WORDSIZE` if needed and `BITS_PER_BYTE`. It exists to satisfy bpftool/libbpf-side userspace builds with lightweight kernel-style constants.

Study note: this is intentionally tiny; any richer kernel bitops behavior must come from other headers or userspace substitutes.

## `sources/bpftool/include/linux/build_bug.h`
Userspace-friendly subset of kernel compile-time assertion helpers. It provides `BUILD_BUG_ON_ZERO`, `BUILD_BUG_ON_MSG`, `BUILD_BUG_ON`, and `BUILD_BUG`, relying on `compiletime_assert()` from `compiler.h`.

Integration role is enabling kernel-style invariants in bpftool sources/headers. Risk/study note: these macros depend on compiler extensions and are about build-time enforcement only, not runtime diagnostics.

## `sources/bpftool/include/linux/compiler-gcc.h`
GCC-specific compiler helper definitions layered under `compiler.h`. It defines `GCC_VERSION`, `fallthrough`, `__compiletime_error`, `__must_be_array`, `__noreturn`, and `__printf`.

Study note: this header supplies the low-level attributes that power higher-level compile-time macros elsewhere; `__must_be_array` is especially relevant for `ARRAY_SIZE` misuse detection.

## `sources/bpftool/include/linux/compiler.h`
Generic compiler abstraction header for bpftool’s userspace kernel-style headers. It implements `compiletime_assert()`, `__same_type`, `__maybe_unused`, and `__weak`, using compiler error attributes when optimization is enabled.

Integration role is foundational: many later headers depend on its assertion/type-check machinery. Risk/study note: behavior varies with compiler feature support and optimization flags, so some checks degrade to no-ops in less capable configurations.

## `sources/bpftool/include/linux/compiler_types.h`
Very small indirection header that includes compiler-specific helpers, currently GCC-only via `linux/compiler-gcc.h` when `__GNUC__` is defined. It is the base include consumed by `compiler.h`.

Study note: this is the extensibility point for compiler-family portability.

## `sources/bpftool/include/linux/err.h`
Minimal kernel-style error-pointer helpers for userspace code: `ERR_PTR`, `PTR_ERR`, `IS_ERR`, `IS_ERR_OR_NULL`, and `MAX_ERRNO`. It depends on Linux types plus `asm/errno.h`.

Integration role is preserving common kernel idioms in bpftool code. Risk/study note: pointer-as-error conventions assume the same signed/unsigned address-space expectations as kernel code.

## `sources/bpftool/include/linux/filter.h`
Defines convenience macros for constructing `struct bpf_insn` literals: ALU, MOV, EXIT, JMP/JMP32, and helper calls (`BPF_EMIT_CALL`). It depends on `linux/bpf.h` opcode macros and is ABI-relevant because it shapes emitted instruction encodings.

Study note: this header is useful when tracing how bpftool or related helpers synthesize raw BPF programs without assembler/frontend involvement.

## `sources/bpftool/include/linux/kernel.h`
Provides a compact set of kernel utility macros for userspace: `container_of`, `max`, `roundup`, `ARRAY_SIZE`, and `round_up`. It depends on `build_bug.h` for array misuse detection.

Integration role is common macro infrastructure for bpftool code and companion headers. Risk/study note: macros rely heavily on GNU `typeof` extensions and expression semantics.

## `sources/bpftool/include/linux/list.h`
A compact intrusive doubly-linked-list implementation mirroring core kernel list APIs: init, add/add_tail, delete, emptiness tests, entry conversion, and common iteration macros including safe iteration. It depends on `linux/types.h` and `container_of`.

Integration role is enabling kernel-style list manipulation in userspace parts of bpftool. Risk/study note: unlike the full kernel header, this subset is small and assumes callers obey list invariants; misuse yields poisoned pointers on delete.

## `sources/bpftool/include/linux/sizes.h`
Defines only `SZ_32K`. It is a trimmed compatibility header for userspace builds that need a kernel-style size constant without importing the full kernel header set.

Study note: if additional size macros are used elsewhere, they must come from other local headers or will require extension here.
