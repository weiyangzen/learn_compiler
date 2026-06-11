## `sources/bpf-next/tools/testing/selftests/kvm/kvm_create_max_vcpus.c`
- Purpose: host-side selftest for `KVM_CAP_MAX_VCPUS` and `KVM_CAP_MAX_VCPU_ID`; it verifies that a VM can create the reported maximum number of vCPUs starting at ID 0, and also near the max-ID boundary when IDs are sparse.
- Key symbols/deps: `test_vcpu_creation()` uses `vm_create_barebones()`, `__vm_vcpu_add()`, and `kvm_vm_free()` from the KVM selftest library; `main()` queries caps with `kvm_check_cap()`, adjusts FD limits via `kvm_set_files_rlimit()`, and enforces `max_vcpu_id >= max_vcpus` with `TEST_ASSERT`.
- Integration/risk/study notes: this is a pure capability contract test, not a guest execution test. It explicitly preserves old-kernel behavior by falling back from `KVM_CAP_MAX_VCPU_ID` to `KVM_CAP_MAX_VCPUS`. Main risk is host/environment sensitivity if reported caps or FD limits are inconsistent.

## `sources/bpf-next/tools/testing/selftests/kvm/kvm_page_table_test.c`
- Purpose: stress KVM page-table lifecycle across three phases: initial mapping creation, mapping updates under dirty logging, and mapping readjustment/coalescing after dirty logging is disabled.
- Key symbols/config: `enum test_stage`, shared `struct test_args`, guest global `guest_test_stage`, and semaphores `test_stage_updated` / `test_stage_completed` coordinate host and multiple vCPU threads. `guest_code()` performs read/write patterns tailored to backing type (`VM_MEM_SRC_ANONYMOUS`, THP, HUGETLB).
- Dependencies/integration: heavily uses selftest infra from `kvm_util.h`, `guest_modes.h`, `ucall_common.h`, and architecture-specific `vcpu_args_set()` / `_vcpu_run()`. `pre_init_before_test()` creates the VM, adds a dedicated memslot, maps GVA->GPA, exports globals to the guest, and sizes the region based on guest mode and host backing granularity.
- Risks/study notes: correctness depends on stage ordering, semaphores, and shared globals crossing host/guest boundaries. The interesting failure mode is stale TLB/page-table state during `KVM_ADJUST_MAPPINGS`; the test is performance-observable too via per-stage timing logs.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/gic.c`
- Purpose: thin guest-side ARM GIC abstraction layer that exposes generic interrupt-controller operations while selecting an implementation once per VM.
- Key symbols: global `gic_common_ops`, `gic_lock`, `gic_dist_init()`, and exported wrappers like `gic_irq_enable()`, `gic_get_and_ack_irq()`, `gic_set_eoi()`, `gic_irq_set_pending()`.
- Dependencies/integration: depends on `gic_private.h` for the ops table, `spinlock.h` for one-time init protection, and `processor.h` for `guest_get_vcpuid()`. Currently only `GIC_V3` is wired up via `gicv3_ops`.
- Risks/study notes: all APIs assert `gic_common_ops` was initialized. The memory barrier `dsb(sy)` after distributor init is important because all vCPUs share the singleton state.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/gic_private.h`
- Purpose: private interface shared by ARM GIC library implementation files.
- Key symbols: `struct gic_common_ops` defines the guest-side ABI for init, CPU init, IRQ enable/disable, IAR/EOIR/DIR operations, priority/group/config, and pending/active state helpers; `extern const struct gic_common_ops gicv3_ops`.
- Integration role: `gic.c` uses this as the dispatch table contract, and `gic_v3.c` provides the concrete implementation.
- Study notes/risk: this header effectively defines the minimum surface any future GIC backend must satisfy; function-pointer completeness matters because all public wrappers assume every slot exists.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/gic_v3.c`
- Purpose: guest-side ARM GICv3 implementation, covering distributor/redistributor init, interrupt register access, system-register CPU interface operations, and LPI redistributor enablement.
- Key symbols/config: `struct gicv3_data`, `GICV3_MAX_CPUS`, `DIST_BIT`, `get_intid_range()`, `gicv3_access_reg()`, `gicv3_cpu_init()`, `gicv3_dist_init()`, `gicv3_init()`, and exported `gicv3_ops`. Register wait helpers (`*_wait_for_rwp`) protect against programming races.
- Dependencies/integration: uses memory-mapped `GICD_*` / `GICR_*` regions and system registers (`ICC_*`) exposed by the VM/vGIC setup code. `gic.c` selects this backend; tests can also call `gic_rdist_enable_lpis()` for ITS/LPI scenarios.
- Risks/study notes: register addressing logic is subtle because SGIs/PPIs use per-CPU redistributors while SPIs use the distributor. Several assumptions are enforced by `GUEST_ASSERT`, notably CPU numbering in `GICR_TYPER`, valid INTID ranges, and bounded SPI count.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/gic_v3_its.c`
- Purpose: guest-side ITS helper library for programming BASER tables, command queue state, and common ITS commands used in interrupt translation tests.
- Key symbols: low-level MMIO helpers (`its_read_u64()`, `its_write_u64()`), table installers (`its_install_table()`, `its_install_cmdq()`), command encoding helpers, `its_send_cmd()`, and higher-level builders like `its_send_mapd_cmd()`, `its_send_mapc_cmd()`, `its_send_mapti_cmd()`, `its_send_invall_cmd()`, `its_send_sync_cmd()`.
- Dependencies/integration: depends on `GITS_*` register definitions, guest-visible ITS mapping from host-side vGIC/ITS setup, and ARM memory barriers (`dsb(ishst)`). It assumes KVM processes the ITS command queue synchronously after `CWRITER` updates.
- Risks/study notes: command encoding is binary-protocol-sensitive and endian-corrected via `its_fixup_cmd()`. `GITS_CMDQ_POLL_ITERATIONS` is `0`, so asynchronous implementations would trip assertions if behavior changes.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/handlers.S`
- Purpose: ARM64 guest exception-vector table and common save/restore stubs for routing exceptions into C.
- Key symbols: `save_registers`, `restore_registers`, `vectors`, `HANDLER`, `HANDLER_INVALID`, and generated entries like `handler_el1h_sync`.
- Dependencies/integration: each valid vector calls `route_exception(sp, vector)` from `processor.c`; invalid vectors jump directly to `kvm_exit_unexpected_exception`.
- Risks/study notes: layout/alignment is ABI-critical: vectors are placed in `.entry.text`, aligned to 0x800 overall and 0x80 per entry. Saved `sp_el1` is observational only and is not restored from handler-modified state.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/processor.c`
- Purpose: main ARM64 selftest architecture backend for page-table construction, vCPU init, exception dispatch, guest mode discovery, and VM/vGIC post-create hooks.
- Key symbols/config: page-table helpers (`pgd_index()`, `pud_index()`, `pmd_index()`, `pte_index()`, `addr_pte()`, `pte_addr()`), mapping functions (`virt_arch_pgd_alloc()`, `virt_arch_pg_map()`, `addr_arch_gva2gpa()`), vCPU setup (`aarch64_vcpu_setup()`), exception plumbing (`route_exception()`, `vm_init_descriptor_tables()`), feature helpers (`vm_supports_el2()`, `aarch64_get_supported_page_sizes()`), and SMCCC wrappers (`smccc_hvc()`, `smccc_smc()`).
- Dependencies/integration: central dependency point for `kvm_util.c`, `guest_modes.c`, ARM assembly handlers, and VGIC support. `kvm_arch_vm_post_create()` optionally enables MTE and configures a default vGICv3; `kvm_arch_vm_finalize_vcpus()` completes VGIC init.
- Risks/study notes: the code mixes guest-mode policy, MMU encoding, and runtime feature probing. LPA2 support is explicit and easy to study via `use_lpa2_pte_format()`. Exception routing depends on a guest-global pointer `exception_handlers` synchronized into the VM.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/spinlock.c`
- Purpose: minimal guest-side ARM64 spinlock implementation for shared library state.
- Key symbols: `spin_lock()` uses `ldaxr`/`stxr`; `spin_unlock()` uses `stlr`.
- Dependencies/integration: used by `gic.c` to serialize one-time distributor initialization across vCPUs.
- Risks/study notes: this is intentionally tiny and assumes a simple integer lock field. Memory ordering comes from acquire/release instructions, not external fences.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/ucall.c`
- Purpose: ARM64 backend for selftest ucalls using MMIO exits.
- Key symbols: guest-global `ucall_exit_mmio_addr`, `ucall_arch_init()`, `ucall_arch_get_ucall()`.
- Dependencies/integration: allocates a guest VA for the MMIO page with `vm_unused_gva_gap()`/`virt_map()`, stores the GPA in `vm->ucall_mmio_addr`, and later decodes `KVM_EXIT_MMIO` from `struct kvm_run`.
- Risks/study notes: the MMIO write contract is strict: write-only and exactly `sizeof(u64)`. This is one of several arch-specific ucall transports wrapped by common ucall logic elsewhere.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/vgic.c`
- Purpose: host-side ARM vGICv3 and ITS setup/manipulation helpers for KVM selftests.
- Key symbols: `kvm_supports_vgic_v3()`, `__vgic_v3_setup()`, `__vgic_v3_init()`, `vgic_v3_setup()`, IRQ inject/state helpers (`kvm_arm_irq_line()`, `kvm_irq_write_ispendr()`, `kvm_irq_write_isactiver()`), and `vgic_its_setup()`.
- Dependencies/integration: uses KVM device ioctls/groups to create and configure `KVM_DEV_TYPE_ARM_VGIC_V3` and `KVM_DEV_TYPE_ARM_VGIC_ITS`, then maps guest-visible GIC/ITS MMIO regions via `virt_map()`.
- Risks/study notes: private IRQ register pokes currently assume vCPU0 for SGIs/PPIs. The setup ordering matters: vCPUs must already exist before `vgic_v3_setup()` because redistributor sizing depends on `nr_vcpus`.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/assert.c`
- Purpose: shared assertion/reporting implementation for selftests, with stack dumping and KSFT-aware exit behavior.
- Key symbols: `test_assert()`, `test_dump_stack()`, `_gettid()`.
- Dependencies/integration: uses `backtrace()`, constructs an `addr2line` pipeline against `/proc/$PPID/exe`, and exits with `KSFT_SKIP` on `EACCES` to classify permission issues as skipped tests.
- Risks/study notes: stack dumping shells out via `system()`, so it is diagnostic rather than hermetic. Assertion failures exit `254`, which many selftests rely on as a hard failure code.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/elf.c`
- Purpose: ELF64 loader used to populate a VM’s initial code/data image from the running test binary.
- Key symbols: `elfhdr_get()` validates ELF identity/class/endianness/header sizes; `kvm_vm_elf_load()` walks `PT_LOAD` program headers, allocates guest VA space with `__vm_alloc()`, zeroes segment memory, and copies file-backed bytes.
- Dependencies/integration: used by `kvm_util.c` during VM creation to load `program_invocation_name` into memslot 0.
- Risks/study notes: only supports ELFCLASS64 and same-endian host/file combinations. Segment permissions are intentionally not enforced yet; the TODO around `phdr.p_flags` is worth noting.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/guest_modes.c`
- Purpose: builds the enabled/supported guest-mode matrix and iterates selected modes for multi-mode tests.
- Key symbols: global `guest_modes[]`, `vm_mode_default`, `guest_modes_append_default()`, `for_each_guest_mode()`, `guest_modes_help()`, `guest_modes_cmdline()`.
- Dependencies/integration: architecture-specific branches call `aarch64_get_supported_page_sizes()` or `riscv64_get_satp_mode()` to compute supported modes; tests like `kvm_page_table_test.c` rely on `for_each_guest_mode()`.
- Risks/study notes: mode enablement and support are separate. `guest_modes_cmdline()` disables all defaults on first explicit `-m`, which is important for reading test CLI behavior.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/guest_sprintf.c`
- Purpose: small guest-safe `snprintf` implementation for environments where libc is unavailable in guest code.
- Key symbols: formatting helpers `number()`, `guest_vsnprintf()`, `guest_snprintf()`, plus flags like `ZEROPAD`, `SIGN`, `LEFT`, `SPECIAL`.
- Dependencies/integration: uses `GUEST_ASSERT` and supports only a constrained format subset (`%c`, `%s`, `%p`, `%n`, `%o`, `%x/%X`, `%d/%i/%u`, `%%`).
- Risks/study notes: buffer writes are guarded by `APPEND_BUFFER_SAFE`, but strings passed to `%s` are trusted. It is kernel-style formatting logic specialized to 64-bit selftests, not a full libc replacement.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/io.c`
- Purpose: retrying wrappers around `write(2)` and `read(2)` that convert short I/O and transient errors into complete transfers or test failures.
- Key symbols: `test_write()` and `test_read()`.
- Dependencies/integration: used by other library code such as `elf.c` to avoid repetitive EINTR/EAGAIN handling.
- Risks/study notes: both wrappers assume the caller expects an exact byte count and treat early EOF as fatal. The `count >= 0` assertions are stylistic since `count` is `size_t`.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/kvm_util.c`
- Purpose: core KVM selftest framework for VM/vCPU lifecycle, memslot management, guest VA/GPA mapping, capability checks, dirty-ring/stats helpers, IRQ helpers, and global selftest initialization.
- Key symbols/config: VM creation path (`____vm_create()`, `__vm_create()`, `__vm_create_with_vcpus()`), memory region machinery (`vm_mem_add()`, `vm_userspace_mem_region_add()`, `vm_mem_region_set_flags()`), vCPU creation (`__vm_vcpu_add()`), mapping helpers (`virt_map()`, `addr_gpa2hva()`, `addr_hva2gpa()`, `addr_gva2hva()`), capability/stat helpers, and constructor `kvm_selftest_init()`.
- Dependencies/integration: this is the hub that all tests and arch backends plug into. It delegates arch-specific behavior through weak hooks like `kvm_arch_vm_post_create()`, `virt_arch_pg_map()`, `vm_arch_vcpu_add()`, and `ucall_init()` flows.
- Risks/study notes: this file carries a lot of policy and compatibility logic: memfd/private memory support, guest memfd handling, page-table sizing heuristics, host signal trapping, and stats FD caching. `vm_mem_add()` is explicitly marked as needing refactor; that is a genuine maintenance hotspot.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/loongarch/exception.S`
- Purpose: LoongArch guest exception entry code for TLB refill and general exception handling.
- Key symbols: `handle_tlb_refill`, `handle_exception`, macros `save_gprs` / `restore_gprs`.
- Dependencies/integration: `handle_exception` saves registers into the `ex_regs` layout expected by C `route_exception()` in `processor.c`; refill handling relies on LoongArch CSR/TLB instructions and page-table conventions.
- Risks/study notes: alignment is critical (`.balign 4096`). The exception stack pointer is pulled from `LOONGARCH_CSR_KS1`, so CSR setup in the C backend must stay consistent.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/loongarch/processor.c`
- Purpose: LoongArch architecture backend for page-table setup, exception handler registration, vCPU register/CSR setup, and guest argument passing.
- Key symbols: `invalid_pgtable[]`, `virt_populate_pte()`, `virt_arch_pg_map()`, `route_exception()`, `loongarch_vcpu_setup()`, `vm_arch_vcpu_add()`, `vcpu_arch_set_entry_point()`.
- Dependencies/integration: pairs with `exception.S`; uses KVM LoongArch register namespaces (`KVM_REG_LOONGARCH_*`) and CSR programming to define paging geometry, exception vectors, TLB parameters, and per-vCPU IDs.
- Risks/study notes: page-table handling seeds every unused level with an “invalid child” page, which is a distinctive design versus zero/unallocated PTEs. Guest mode support is very narrow here: only 16K-page LoongArch modes shown in the switch are accepted.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/loongarch/ucall.c`
- Purpose: LoongArch MMIO-based ucall transport, structurally matching the ARM64 variant.
- Key symbols: guest-global `ucall_exit_mmio_addr`, `ucall_arch_init()`, `ucall_arch_get_ucall()`.
- Dependencies/integration: allocates and maps a dedicated MMIO GPA/VA pair and recognizes the corresponding `KVM_EXIT_MMIO`.
- Risks/study notes: same strict assumptions as ARM64: write exit only, exact `u64` payload, and per-VM guest global storage.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/lru_gen_util.c`
- Purpose: helper library for parsing multigenerational LRU memcg stats and issuing aging commands through the kernel’s debugfs interface.
- Key symbols: `struct memcg_stats_parse_context`, the three parse-state handlers, `lru_gen_read_memcg_stats()`, `lru_gen_do_aging()`, `lru_gen_find_generation()`, `lru_gen_usable()`.
- Dependencies/integration: consumes `LRU_GEN_DEBUGFS` / `LRU_GEN_ENABLED_PATH` and fills `struct memcg_stats` / `struct node_stats` / `struct generation_stats` defined in the header. It is library code for memory-reclaim-related selftests, not KVM-specific execution.
- Risks/study notes: parser correctness depends on the exact debugfs text layout. It uses a re-dispatch loop with `ctx.consumed` to handle section transitions without losing lines; that is the main behavior to understand when modifying it.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/memstress.c`
- Purpose: reusable memory-stress harness for KVM tests, creating guest memory regions, configuring vCPU access patterns, spinning worker threads, and toggling dirty logging.
- Key symbols/config: global `memstress_args`, guest entry `memstress_guest_code()`, `memstress_create_vm()`, `memstress_setup_vcpus()`, thread helpers (`memstress_start_vcpu_threads()`, `memstress_join_vcpu_threads()`), and dirty-log helpers.
- Dependencies/integration: builds on `kvm_util`, `processor`, `ucall_common`, and arch-specific `vcpu_args_set()`. It supports optional nested virtualization through weak hooks `memstress_nested_pages()` and `memstress_setup_nested()`.
- Risks/study notes: guest/host synchronization is intentionally loose; vCPU threads busy-wait for the global “all running” flag. Test behavior is highly parameterized by page size, slot count, memory backing type, random vs sequential access, and write percentage.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/rbtree.c`
- Purpose: local shim that reuses the shared kernel `lib/rbtree.c` implementation.
- Key symbols: none locally beyond the single `#include`.
- Integration role: lets the selftest library use RB-tree operations without duplicating the implementation.
- Study notes/risk: behavior is entirely inherited from the included source; this file exists for build wiring, not logic.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/riscv/handlers.S`
- Purpose: RISC-V guest exception entry that saves full register/CSR context, calls C exception routing, restores context, and returns with `sret`.
- Key symbols: `save_context`, `restore_context`, `exception_vectors`.
- Dependencies/integration: calls `route_exception` from `riscv/processor.c`; saved layout must match the `pt_regs`/register structure expected by that C code.
- Risks/study notes: register save order and stack layout are ABI-critical. The handler preserves `sepc`, `sstatus`, `stval`, and `scause` explicitly.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/riscv/processor.c`
- Purpose: RISC-V architecture backend for page-table creation, SATP/MMU programming, vCPU initialization, exception routing, SBI helpers, and vector-table installation.
- Key symbols: page-table helpers (`pte_addr()`, `pte_index()`), mapping functions (`virt_arch_pgd_alloc()`, `virt_arch_pg_map()`, `addr_arch_gva2gpa()`), vCPU flows (`riscv_vcpu_mmu_setup()`, `vm_arch_vcpu_add()`), exception routing (`route_exception()`), SBI helpers (`sbi_ecall()`, `guest_sbi_probe_extension()`), and guest-mode detection (`riscv64_get_satp_mode()`).
- Dependencies/integration: integrates with `guest_modes.c`, RISC-V assembly handlers, and KVM one-reg accessors. Secondary vCPUs are explicitly powered on via `KVM_SET_MP_STATE`.
- Risks/study notes: SATP mode validation is strict against host-reported maximum mode. Default unexpected traps go through a selftests SBI extension instead of MMIO, which is the notable arch-specific ucall/exception path difference.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/riscv/ucall.c`
- Purpose: RISC-V ucall backend using `KVM_EXIT_RISCV_SBI` and a custom selftests SBI extension.
- Key symbols: `ucall_arch_get_ucall()`, switch over `run->riscv_sbi.function_id` handling `KVM_RISCV_SELFTESTS_SBI_UCALL` and `KVM_RISCV_SELFTESTS_SBI_UNEXP`.
- Dependencies/integration: pairs with SBI calls from guest code in `riscv/processor.c`.
- Risks/study notes: unexpected traps immediately dump vCPU state and assert, so the SBI function ID space is part of the testing ABI.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/s390/diag318_test_handler.c`
- Purpose: ad hoc helper to exercise and decode the s390 `DIAGNOSE 0x0318` intercept path through userspace.
- Key symbols: `guest_code()`, `diag318_handler()`, `get_diag318_info()`, constants `ICPT_INSTRUCTION` and `IPA0_DIAG`.
- Dependencies/integration: spins up a one-vCPU VM with `vm_create_with_one_vcpu()`, expects `KVM_EXIT_S390_SIEIC`, decodes the operand register from the intercept IPA, and caches the result.
- Risks/study notes: gracefully returns `0` and prints a one-time skip message if `KVM_CAP_S390_DIAG318` is unavailable. This is more of a utility probe than a general framework piece.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/s390/facility.c`
- Purpose: storage definition unit for s390 facility-detection globals.
- Key symbols: `u64 stfl_doublewords[NB_STFL_DOUBLEWORDS]` and `bool stfle_flag`.
- Integration role: provides backing storage for declarations in `facility.h`.
- Study notes/risk: no logic here; value lifecycle is entirely external.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/s390/processor.c`
- Purpose: s390 architecture backend for region/segment/page-table setup, vCPU state initialization, and guest argument/register plumbing.
- Key symbols: `virt_arch_pgd_alloc()`, `virt_alloc_region()`, `virt_arch_pg_map()`, `addr_arch_gva2gpa()`, `vm_arch_vcpu_add()`, `vcpu_arch_set_entry_point()`, `vcpu_args_set()`.
- Dependencies/integration: uses s390-specific page-table formats (`REGION_ENTRY_*`, `PAGE_INVALID`), KVM `kvm_regs`/`kvm_sregs`, and writes PSW fields directly through `vcpu->run`.
- Risks/study notes: assumes host/guest page size equals `PAGE_SIZE`; unsupported page sizes fail immediately. Unlike some other backends, `assert_on_unhandled_exception()` is empty, so tests rely on other exit-path validation.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/s390/ucall.c`
- Purpose: s390 ucall backend that decodes a specific DIAG intercept pattern from `KVM_EXIT_S390_SIEIC`.
- Key symbols: `ucall_arch_get_ucall()`, intercept checks on `icptcode`, `ipa`, and `ipb`, and extraction of the payload pointer from the selected GPR.
- Dependencies/integration: this is the s390-specific transport used by common ucall logic.
- Risks/study notes: the intercept signature is tightly encoded; any change in the guest-side DIAG convention would break decoding here.
