## `sources/bpf-next/net/xfrm/xfrm_user.c`
Purpose: Netlink user interface for XFRM/IPsec state and policy management. It validates user-supplied netlink attributes, constructs/destructs `xfrm_state`/`xfrm_policy`, handles dumps/queries, and multicasts kernel events.

Important symbols/configuration: `verify_newsa_info`, `xfrm_state_construct`, `xfrm_add_sa`, `xfrm_get_policy`, `xfrm_dispatch`, `xfrma_policy`, `netlink_mgr`; many paths are gated by `CONFIG_IPV6`, `CONFIG_XFRM_MIGRATE`, `CONFIG_XFRM_SUB_POLICY`, `CONFIG_SECURITY`. Attribute-policy tables and `xfrm_msg_min[]` define ABI expectations.

Dependencies/integration: Sits between `NETLINK_XFRM` requests and core XFRM state/policy code (`xfrm_state_*`, `xfrm_policy_*`, `xfrm_dev_*`, LSM hooks, translator/compat layer). Also registers an `xfrm_mgr` so kernel XFRM events are surfaced back to userspace.

Risks: Very large attack surface for malformed netlink input; correctness depends on tight length/protocol/mode checks and direction-specific invariants. Subtle compatibility risks exist around compat translation, replay/ESN handling, offload, security-context sizing, and mode-specific options like IPTFS.

Study notes: Read it as three layers: validation helpers, object construction/lookup/update handlers, then notification/dump plumbing. `xfrm_dispatch[]` is the routing table; `copy_to/from_user_*` helpers expose the stable userspace ABI.

## `sources/bpf-next/rust/Makefile`
Purpose: Build orchestration for the kernel Rust subsystem, including crates, proc-macros, generated bindings, rustdoc, doctests, helper exports, and special linker/object-tool handling.

Important symbols/configuration: `obj-$(CONFIG_RUST)`, `always-*`, `rustdoc-*`, `rusttestlib-*`, `bindgen_*`, `rule_rustc_library`, `redirect-intrinsics`, `exports_*_generated.h`. Behavior changes with `CONFIG_RUST_INLINE_HELPERS`, `CONFIG_RUST_KERNEL_DOCTESTS`, `CONFIG_CC_IS_CLANG`, `CONFIG_MODVERSIONS`, `CONFIG_LTO`, architecture selectors, and Rust version probes.

Dependencies/integration: Pulls from kernel build vars (`rust_flags`, `c_flags`, `HOSTCC`, `LLVM_LINK`, `OBJCOPY`, `objtool`), generates Rust bindings from C headers/helpers, builds proc-macro support crates (`proc_macro2`, `quote`, `syn`), and exports Rust-visible symbols for modules.

Risks: High build fragility from toolchain-version conditionals, GCC-vs-libclang bindgen compatibility hacks, ABI workarounds, and custom target/sysroot handling. Helper inlining vs separate object generation materially affects symbol export and codegen paths.

Study notes: The main flow is: build `core`/`compiler_builtins`/FFI, generate bindings, compile proc macros, compile kernel crates, optionally link helper bitcode, then export symbols. The file is also the ABI contract for how Rust code reaches C helpers and compiler intrinsics.

## `sources/bpf-next/rust/bindings/bindings_helper.h`
Purpose: Aggregates C headers and constant helpers used by `bindgen` to generate Rust bindings.

Important symbols/configuration: Large include set for kernel subsystems plus explicit constant aliases like `RUST_CONST_HELPER_GFP_KERNEL`, `RUST_CONST_HELPER_VM_*`; conditional includes/constants under `CONFIG_DRM_PANIC_SCREEN_QR_CODE`, `CONFIG_GPU_BUDDY`, `CONFIG_ANDROID_BINDER_IPC_RUST`.

Dependencies/integration: Consumed by the `bindgen` rules in `rust/Makefile`; output feeds `bindings_generated.rs`. The early `linux/hrtimer_types.h` include is a workaround for bindgen enum forward-reference issues.

Risks: Header ordering and config-dependent includes can silently change generated Rust types. The constant-helper section is ABI-relevant because downstream Rust code expects sanitized names and stable integer representations.

Study notes: Distinguish two roles: header surface selection and bindgen workarounds. The `RUST_CONST_HELPER_*` names are later rewritten by the Makefile to drop the prefix in generated Rust.

## `sources/bpf-next/rust/bindings/lib.rs`
Purpose: `no_std` Rust crate exposing generated C bindings and helper wrappers.

Important symbols/configuration: `bindings_raw`, `bindings_helper`, `pub use bindings_raw::*`, `compat_ptr_ioctl`; feature gate `#![feature(cfi_encoding)]`; local aliases for blocklisted kernel integer types; unsafe `Zeroable` impl for `__BindgenBitfieldUnit`.

Dependencies/integration: Includes generated files from `$(OBJTREE)/rust/bindings/`; depends on `pin_init` traits and on helper bindings emitted from `helpers.c`. Serves as the low-level bridge used by higher-level `kernel` abstractions.

Risks: Very permissive lint suppression reflects intentionally ugly generated code; direct use bypasses safer wrappers. Generated-item drift can break consumers at compile time or, worse, through ABI mismatches.

Study notes: The two-module structure matters: `bindings_raw` owns the raw bindgen output, `bindings_helper` overlays callable helper functions. `compat_ptr_ioctl` shows the pattern for config-shaped Rust APIs.

## `sources/bpf-next/rust/build_error.rs`
Purpose: Tiny crate providing `rust_build_error`, a const function that always panics to force compile-time or build-time failure.

Important symbols/configuration: `build_error`, annotated with `#[inline(never)]`, `#[cold]`, `#[export_name = "rust_build_error"]`, `#[track_caller]`.

Dependencies/integration: Used by `build_assert!`-style infrastructure from the kernel Rust side; exported conditionally for modules via `exports.c` and `CONFIG_RUST_BUILD_ASSERT_ALLOW`.

Risks: Semantics depend on optimizer/const-eval behavior; that is intentional but subtle. The stable exported symbol name is ABI-relevant for out-of-line call sites.

Study notes: It is intentionally minimal. The interesting part is not logic, but how build-time enforcement is implemented through a panic-only const fn.

## `sources/bpf-next/rust/compiler_builtins.rs`
Purpose: Replaces a narrow subset of Rust `compiler_builtins` with panic stubs so unsupported float/128-bit operations fail loudly.

Important symbols/configuration: `define_panicking_intrinsics!`; exported `__rust*` intrinsic names for float, `i128`, `u128`, and ARM EABI helpers. Uses `#![feature(compiler_builtins)]`, `#![compiler_builtins]`, `#![no_builtins]`.

Dependencies/integration: Tied directly to `redirect-intrinsics` in `rust/Makefile`, which rewrites references from `core.o` to these `__rust...` symbols.

Risks: If Rust code or `core` unexpectedly depends on these operations at runtime, the kernel will panic. Symbol list must stay synchronized with the Makefile, or unresolved/misrouted intrinsics can appear.

Study notes: This is a defensive compatibility shim, not a real implementation. The comment about upstreaming feature gates to `core` explains why these stubs exist.

## `sources/bpf-next/rust/exports.c`
Purpose: C shim that exports Rust-generated symbols to loadable modules using normal kernel `EXPORT_SYMBOL_GPL` machinery.

Important symbols/configuration: `EXPORT_SYMBOL_RUST_GPL`, includes generated export headers, conditionally exports `rust_build_error` under `CONFIG_RUST_BUILD_ASSERT_ALLOW`, omits helper exports when `CONFIG_RUST_INLINE_HELPERS`.

Dependencies/integration: Consumes generated headers from the Rust build and relies on Rust v0 symbol mangling to make C identifiers legal.

Risks: Export surface is broad and GPL-only by design. Mismatch between generated headers and linked objects would cause missing or stale exports.

Study notes: This file exists because Rust does not directly reproduce kernel export-macro logic. It is small but central to Rust module ABI.

## `sources/bpf-next/rust/ffi.rs`
Purpose: Defines Rust aliases for kernel C primitive/FFI types.

Important symbols/configuration: `alias!` macro, `c_char = u8`, `c_long = isize`, `c_ulong = usize`, and re-exports `c_void`/`CStr`.

Dependencies/integration: Used by low-level Rust crates (`bindings`, `kernel`) instead of `core::ffi` because kernel ABI differs from platform defaults.

Risks: Any wrong alias here is systemic ABI breakage. The size assertions only check width equality with `core::ffi`, not semantic calling-convention differences beyond what the mapping already assumes.

Study notes: `c_char` being always unsigned is a kernel-specific divergence worth remembering. This crate is foundational for every extern C signature.

## `sources/bpf-next/rust/helpers/atomic.c`
Purpose: Generated wrappers exposing `atomic_t` and `atomic64_t` APIs to Rust as callable functions.

Important symbols/configuration: Large family of `rust_helper_atomic_*` and `rust_helper_atomic64_*` functions covering read/set/RMW/ordering variants; marked generated and included into `helpers.c`.

Dependencies/integration: Wraps `linux/atomic.h` APIs so bindgen can expose stable callable symbols instead of macros/inlines.

Risks: Very wide API surface; ordering suffixes must match kernel semantics exactly. Because it is generated, regeneration drift matters more than manual edits.

Study notes: Treat this as a coverage matrix of integer atomics and memory-order variants. Names mirror kernel atomic API closely.

## `sources/bpf-next/rust/helpers/atomic_ext.c`
Purpose: Adds helper coverage for non-`atomic_t` atomics like `s8`, `s16`, and pointer-sized read/set/xchg/try_cmpxchg primitives.

Important symbols/configuration: `GEN_READ_SET_HELPERS`, `GEN_XCHG_HELPERS`, `GEN_TRY_CMPXCHG_HELPERS`; helpers for `i8`, `i16`, and `ptr`.

Dependencies/integration: Uses `READ_ONCE`, `WRITE_ONCE`, `smp_load_acquire`, `smp_store_release`, `xchg*`, `try_cmpxchg*`. Included by `helpers.c`.

Risks: Architecture assumptions are documented but not enforced here; supported Rust architectures must provide the underlying primitives. Pointer helpers expose concurrency-sensitive raw-pointer manipulation.

Study notes: This complements `atomic.c` where kernel typed atomics are insufficient. The comments explain why the arch matrix matters.

## `sources/bpf-next/rust/helpers/auxiliary.c`
Purpose: Rust-callable wrappers for auxiliary bus device teardown helpers.

Important symbols/configuration: `rust_helper_auxiliary_device_uninit`, `rust_helper_auxiliary_device_delete`.

Dependencies/integration: Thin wrappers over `linux/auxiliary_bus.h`; exposed through generated helper bindings.

Risks: Lifecycle-sensitive APIs; misuse from Rust can double-delete or operate after registration state changes.

Study notes: Minimal file; the important context is that Rust needs callable symbols for otherwise inline-ish C APIs.

## `sources/bpf-next/rust/helpers/barrier.c`
Purpose: Exposes SMP memory barriers to Rust.

Important symbols/configuration: `rust_helper_smp_mb`, `rust_helper_smp_wmb`, `rust_helper_smp_rmb`.

Dependencies/integration: Wraps `asm/barrier.h` primitives; used by Rust synchronization code needing explicit ordering.

Risks: Semantics are architectural and easy to misuse. These wrappers provide no extra safety over raw barriers.

Study notes: This is one of the clearest examples of the helper pattern: convert macro-like primitives into linkable symbols.

## `sources/bpf-next/rust/helpers/binder.c`
Purpose: Rust helpers for Binder-adjacent list-LRU walking and task-work init.

Important symbols/configuration: `rust_helper_list_lru_count`, `rust_helper_list_lru_walk`, `rust_helper_init_task_work`.

Dependencies/integration: Depends on `linux/list_lru.h` and `linux/task_work.h`; likely intended for Rust Binder support mentioned elsewhere.

Risks: Callback-driven APIs (`list_lru_walk_cb`, task-work functions) cross the Rust/C boundary and need exact calling-convention and lifetime discipline.

Study notes: Even though file name is Binder-specific, the helpers are generic kernel facilities currently needed by Binder Rust code.

## `sources/bpf-next/rust/helpers/bitmap.c`
Purpose: Exposes `bitmap_copy_and_extend` to Rust.

Important symbols/configuration: `rust_helper_bitmap_copy_and_extend`.

Dependencies/integration: Thin wrapper over `linux/bitmap.h`.

Risks: Caller must size destination and bit counts correctly; helper adds no validation.

Study notes: Single-purpose bridge for a macro/static-inline style bitmap API.

## `sources/bpf-next/rust/helpers/bitops.c`
Purpose: Rust helpers for bit operations and fallback find-bit symbols.

Important symbols/configuration: `rust_helper___set_bit`, `rust_helper_set_bit`, etc., plus deliberately unprefixed `_find_first_zero_bit`, `_find_next_zero_bit`, `_find_first_bit`, `_find_next_bit` under `#ifdef`.

Dependencies/integration: Uses `linux/bitops.h` and `linux/find.h`; unprefixed exported names are chosen to match C declarations.

Risks: The conditional fallback behavior means symbol presence depends on whether C already provides definitions. That can affect generated bindings and link behavior per architecture/config.

Study notes: The comment about omitting `rust_helper_` is the key non-obvious detail.

## `sources/bpf-next/rust/helpers/blk.c`
Purpose: Exposes blk-mq request/PDU conversions to Rust.

Important symbols/configuration: `rust_helper_blk_mq_rq_to_pdu`, `rust_helper_blk_mq_rq_from_pdu`.

Dependencies/integration: Wraps `blk_mq_rq_to_pdu` / `blk_mq_rq_from_pdu`.

Risks: PDU typing is inherently unsafe; Rust side must know the exact embedded request-private layout.

Study notes: These helpers are ABI-sensitive because they bridge raw pointer arithmetic hidden in C macros.

## `sources/bpf-next/rust/helpers/bug.c`
Purpose: Rust access to fatal/assertion-like kernel macros.

Important symbols/configuration: `rust_helper_BUG`, `rust_helper_WARN_ON`.

Dependencies/integration: Wraps `linux/bug.h` macros.

Risks: Directly exposes kernel crash/reporting primitives. Rust abstractions should tightly control use.

Study notes: Small file, but safety expectations are social rather than enforced.

## `sources/bpf-next/rust/helpers/build_assert.c`
Purpose: Compile-time ABI assertion that C `size_t` matches Rust `usize` assumptions.

Important symbols/configuration: Single `static_assert` comparing size/alignment of `size_t` and `uintptr_t`.

Dependencies/integration: Included into `helpers.c`, so the Rust helper translation unit fails early on incompatible ABIs.

Risks: Intentional hard build break on unsupported ABIs. This guards many generated-binding assumptions.

Study notes: This is more policy than runtime code; it protects the whole Rust FFI layer.

## `sources/bpf-next/rust/helpers/build_bug.c`
Purpose: Exposes `errname()` to Rust.

Important symbols/configuration: `rust_helper_errname`.

Dependencies/integration: Wraps `linux/errname.h`.

Risks: Mostly trivial; returned pointer lifetime is whatever `errname()` guarantees.

Study notes: File name is slightly misleading; it is about error-name lookup, not build bugs.

## `sources/bpf-next/rust/helpers/clk.c`
Purpose: Clock framework helpers for Rust, especially where C only offers inline implementations.

Important symbols/configuration: `rust_helper_clk_*`; some wrappers only emitted when `!CONFIG_HAVE_CLK` or `!CONFIG_HAVE_CLK_PREPARE`, others always.

Dependencies/integration: Wraps `linux/clk.h` APIs.

Risks: Config-dependent compilation changes which helpers exist. Rust bindings/users must match those conditions.

Study notes: The conditional blocks matter more than the individual wrappers.

## `sources/bpf-next/rust/helpers/completion.c`
Purpose: Exposes completion initialization to Rust.

Important symbols/configuration: `rust_helper_init_completion`.

Dependencies/integration: Thin wrapper over `init_completion`.

Risks: None beyond normal synchronization misuse.

Study notes: Single helper, typical pattern.

## `sources/bpf-next/rust/helpers/cpu.c`
Purpose: Exposes `raw_smp_processor_id()` to Rust.

Important symbols/configuration: `rust_helper_raw_smp_processor_id`.

Dependencies/integration: Uses `linux/smp.h`.

Risks: Same caveats as C: calling in migratable/preemptible context can be semantically wrong.

Study notes: Very thin, but concurrency semantics matter.

## `sources/bpf-next/rust/helpers/cpufreq.c`
Purpose: Optional Rust helper for registering energy model data from cpufreq.

Important symbols/configuration: `rust_helper_cpufreq_register_em_with_opp` under `CONFIG_CPU_FREQ`.

Dependencies/integration: Wraps `cpufreq_register_em_with_opp`.

Risks: Helper disappears when cpufreq is off; Rust code must gate accordingly.

Study notes: Another example of config-driven FFI surface.

## `sources/bpf-next/rust/helpers/cpumask.c`
Purpose: Exposes common cpumask operations and allocation helpers to Rust.

Important symbols/configuration: set/clear/test/copy/weight/allocation helpers; `free_cpumask_var` only under `!CONFIG_CPUMASK_OFFSTACK`.

Dependencies/integration: Wraps `linux/cpumask.h`.

Risks: `cpumask_var_t` allocation/free rules depend on config. Rust abstractions must encode that ownership distinction correctly.

Study notes: Good candidate to compare against higher-level Rust wrappers if studying ergonomics.

## `sources/bpf-next/rust/helpers/cred.c`
Purpose: Exposes credential refcount helpers.

Important symbols/configuration: `rust_helper_get_cred`, `rust_helper_put_cred`.

Dependencies/integration: Wraps `linux/cred.h`.

Risks: Straight lifetime/refcount concerns; Rust side should turn these into owned/borrowed credential types.

Study notes: Minimal but foundational for security-sensitive ownership.

## `sources/bpf-next/rust/helpers/device.c`
Purpose: Exposes driver-managed cleanup and device drvdata/name helpers.

Important symbols/configuration: `rust_helper_devm_add_action`, `rust_helper_devm_add_action_or_reset`, `rust_helper_dev_get_drvdata`, `rust_helper_dev_set_drvdata`, `rust_helper_dev_name`.

Dependencies/integration: Key bridge for Rust device/driver abstractions.

Risks: Callback signatures and drvdata typing are raw/unsafe. `devm_*` actions are lifecycle-critical.

Study notes: This helper set is central for building idiomatic Rust driver wrappers.

## `sources/bpf-next/rust/helpers/dma-resv.c`
Purpose: Exposes DMA reservation object lock/unlock.

Important symbols/configuration: `rust_helper_dma_resv_lock`, `rust_helper_dma_resv_unlock`.

Dependencies/integration: Wraps `linux/dma-resv.h`; lock API includes optional wound/wait context.

Risks: Lock ordering and ww-mutex semantics are easy to misuse from Rust.

Study notes: Thin wrapper, but ownership/locking abstraction on Rust side will be the real complexity.

## `sources/bpf-next/rust/helpers/dma.c`
Purpose: Rust-callable DMA allocation/mapping/mask helpers.

Important symbols/configuration: `rust_helper_dma_alloc_attrs`, `dma_free_attrs`, `dma_set_mask*`, `dma_map_sgtable`, `dma_max_mapping_size`, `dma_set_max_seg_size`.

Dependencies/integration: Bridges `linux/dma-mapping.h` into Rust drivers.

Risks: DMA direction, coherency masks, sg-table mapping lifetime, and device capability setup are all correctness-critical and hardware-visible.

Study notes: This file represents one of the higher-risk FFI surfaces because misuse escapes type safety into device corruption.

## `sources/bpf-next/rust/helpers/drm.c`
Purpose: Optional helpers for DRM GEM and shmem GEM operations.

Important symbols/configuration: `rust_helper_drm_gem_object_get/put`, `drm_vma_node_offset_addr`, and shmem GEM helpers gated by `CONFIG_DRM_GEM_SHMEM_HELPER`, all under `CONFIG_DRM`.

Dependencies/integration: Supports Rust DRM driver work; wraps refcount, mmap, sg-table, vmap/vunmap, print-info operations.

Risks: Strong config dependence and object-lifetime sensitivity. GEM/shmem helpers imply memory-management and mmap ABI obligations.

Study notes: Read together with `bindings_helper.h` DRM includes; this is the callable part of that surface.

## `sources/bpf-next/rust/helpers/err.c`
Purpose: Exposes standard error-pointer helpers.

Important symbols/configuration: `rust_helper_ERR_PTR`, `rust_helper_IS_ERR`, `rust_helper_PTR_ERR`.

Dependencies/integration: Basic building block for Rust wrappers around C APIs returning encoded error pointers.

Risks: Rust must preserve the distinction between null, error pointers, and valid pointers.

Study notes: These helpers usually sit beneath safer Rust `Result` conversions.

## `sources/bpf-next/rust/helpers/fs.c`
Purpose: Exposes `get_file()` to Rust.

Important symbols/configuration: `rust_helper_get_file`.

Dependencies/integration: File refcount helper for Rust filesystem or driver code.

Risks: Reference leaks or use-after-put if wrapped poorly.

Study notes: Tiny file; importance comes from lifetime management, not complexity.

## `sources/bpf-next/rust/helpers/gpu.c`
Purpose: Optional GPU buddy allocator helpers.

Important symbols/configuration: `rust_helper_gpu_buddy_block_offset`, `rust_helper_gpu_buddy_block_order` under `CONFIG_GPU_BUDDY`.

Dependencies/integration: Supports Rust GPU code where buddy allocator internals matter.

Risks: Helpers expose allocator internals, so Rust wrappers must still maintain allocator invariants externally.

Study notes: Pairs with constant exposure in `bindings_helper.h`.

## `sources/bpf-next/rust/helpers/helpers.c`
Purpose: Central aggregation unit for all Rust C helpers, controlling inline-vs-bindgen behavior and helper inclusion.

Important symbols/configuration: `__rust_helper` macro changes under `__BINDGEN__`; includes every helper `.c` fragment in alphabetical order.

Dependencies/integration: Compiled either as C object or LLVM bitcode depending on `CONFIG_RUST_INLINE_HELPERS`; also serves as bindgen input for helper symbol generation.

Risks: Translation-unit aggregation means compile failures or macro interactions here affect the entire helper surface. Inline behavior differences can change symbol-export and inlining outcomes.

Study notes: This is the hub of the helper architecture. The `__rust_helper` comment explains why helpers are force-inlined in normal builds.

## `sources/bpf-next/rust/helpers/io.c`
Purpose: Exposes MMIO and resource-region helpers to Rust.

Important symbols/configuration: `ioremap*`, `iounmap`, `read{b,w,l,q}*`, `write{b,w,l,q}*`, `resource_size`, `request_*region`, `release_*region`; `readq/writeq` only on `CONFIG_64BIT`.

Dependencies/integration: Critical for Rust device drivers touching MMIO and IO/memory resources.

Risks: Raw MMIO access is highly architecture/device-sensitive; ordering variants and resource reservation correctness matter. Pointer provenance is entirely unsafe.

Study notes: This file is a core driver-facing FFI surface.

## `sources/bpf-next/rust/helpers/irq.c`
Purpose: Exposes `request_irq()` to Rust.

Important symbols/configuration: `rust_helper_request_irq`.

Dependencies/integration: Enables Rust drivers to register C ABI IRQ handlers.

Risks: Handler ABI, `dev_id` lifetime, and shared-IRQ flags are all unmanaged here.

Study notes: Expect higher-level Rust abstractions elsewhere to provide safer IRQ registration.

## `sources/bpf-next/rust/helpers/jump_label.c`
Purpose: Provides `static_key_count` helper only when not already available inline via `CONFIG_JUMP_LABEL`.

Important symbols/configuration: `rust_helper_static_key_count` under `!CONFIG_JUMP_LABEL`.

Dependencies/integration: Jump-label/statickey support for Rust.

Risks: Surface changes with config; helper only exists in the fallback case.

Study notes: This pattern shows how helpers sometimes exist specifically to compensate for inline-only C implementations.

## `sources/bpf-next/rust/helpers/kunit.c`
Purpose: Exposes current KUnit test retrieval to Rust tests.

Important symbols/configuration: `rust_helper_kunit_get_current_test`.

Dependencies/integration: Used by Rust KUnit support and doctest/test infrastructure.

Risks: Test-context dependence; meaningless outside KUnit execution.

Study notes: Small but important for integrating Rust tests with kernel test harness state.

## `sources/bpf-next/rust/helpers/list.c`
Purpose: Exposes minimal linked-list initialization and append helpers.

Important symbols/configuration: `rust_helper_INIT_LIST_HEAD`, `rust_helper_list_add_tail`.

Dependencies/integration: Supports Rust wrappers around kernel intrusive lists.

Risks: Intrusive list invariants remain fully manual; double insertion or corruption is easy if abstractions are weak.

Study notes: Minimal helper set suggests Rust side likely defines higher-level list APIs.

## `sources/bpf-next/rust/helpers/maple_tree.c`
Purpose: Exposes maple tree initialization with flags.

Important symbols/configuration: `rust_helper_mt_init_flags`.

Dependencies/integration: Bridge to `linux/maple_tree.h`.

Risks: Only init is exposed here; tree invariants will be enforced elsewhere or not at all.

Study notes: Single helper, useful mostly as part of a broader Rust maple-tree wrapper.

## `sources/bpf-next/rust/helpers/mm.c`
Purpose: Exposes mm/vma refcount and lock helpers.

Important symbols/configuration: `mmgrab`, `mmdrop`, `mmget`, `mmget_not_zero`, mmap read lock/trylock/unlock, `vma_lookup`, `vma_end_read`.

Dependencies/integration: Important for Rust memory-management and proc/fs-like code.

Risks: Locking and VMA lifetime rules are subtle; `vma_end_read` indicates lockless/read-side protocols that Rust wrappers must preserve.

Study notes: One of the more semantics-heavy helper files.

## `sources/bpf-next/rust/helpers/mutex.c`
Purpose: Exposes mutex primitives and lockdep-aware initialization/assertion.

Important symbols/configuration: `rust_helper_mutex_lock`, `mutex_trylock`, `__mutex_init`, `mutex_assert_is_held`, `mutex_destroy`.

Dependencies/integration: Basis for Rust mutex abstractions.

Risks: Raw APIs permit deadlocks and misuse; naming suggests Rust side wraps lock-class keys and assertions.

Study notes: Similar role to `spinlock.c`, but simpler semantics.

## `sources/bpf-next/rust/helpers/of.c`
Purpose: Exposes `is_of_node()`.

Important symbols/configuration: `rust_helper_is_of_node`.

Dependencies/integration: Tiny OF/fwnode inspection bridge.

Risks: None beyond usual pointer validity.

Study notes: Useful mainly with other firmware-node abstractions.

## `sources/bpf-next/rust/helpers/page.c`
Purpose: Exposes page allocation, local mapping, and optional NUMA-id lookup.

Important symbols/configuration: `rust_helper_alloc_pages`, `kmap_local_page`, `kunmap_local`, `page_to_nid` under `!NODE_NOT_IN_PAGE_FLAGS`.

Dependencies/integration: Foundation for Rust page abstractions and vmalloc-page iteration.

Risks: Page mapping APIs are preemption/context-sensitive. `page_to_nid` availability varies by architecture/config.

Study notes: Relevant when reading `kernel/alloc/allocator.rs` and page-iterator code.

## `sources/bpf-next/rust/helpers/pci.c`
Purpose: Exposes basic PCI identity/resource helpers and optional MSI vector APIs.

Important symbols/configuration: `rust_helper_pci_dev_id`, `pci_resource_start/len`, `dev_is_pci`; IRQ-vector helpers only under `!CONFIG_PCI_MSI`.

Dependencies/integration: Used by Rust PCI drivers.

Risks: The `!CONFIG_PCI_MSI` guard is non-obvious and changes available helpers. Resource access is raw; lifetimes belong to PCI core.

Study notes: The MSI conditional likely exists because some functions are inline/real depending on config.

## `sources/bpf-next/rust/helpers/pid_namespace.c`
Purpose: Exposes pid-namespace refcount helpers and safe-ish task-to-pid-ns acquisition.

Important symbols/configuration: `rust_helper_get_pid_ns`, `put_pid_ns`, `task_get_pid_ns`; uses `guard(rcu)()` internally.

Dependencies/integration: Bridges pid-namespace lifetime management for Rust task/process code.

Risks: `task_get_pid_ns` encodes an RCU critical section internally, but returned ownership still must be released correctly.

Study notes: This file demonstrates wrapping a slightly more complex access pattern, not just a direct function call.

## `sources/bpf-next/rust/helpers/platform.c`
Purpose: Exposes `dev_is_platform()`.

Important symbols/configuration: `rust_helper_dev_is_platform`.

Dependencies/integration: Platform-device classification helper for Rust drivers.

Risks: Minimal.

Study notes: Single-purpose type-test helper.

## `sources/bpf-next/rust/helpers/poll.c`
Purpose: Exposes `poll_wait()` to Rust file operations.

Important symbols/configuration: `rust_helper_poll_wait`.

Dependencies/integration: Needed for Rust `poll` implementations over wait queues.

Risks: Requires correct `poll_table` and wait-queue lifetime management.

Study notes: Inclusion of `linux/export.h` is unusual but not otherwise explained here.

## `sources/bpf-next/rust/helpers/processor.c`
Purpose: Exposes `cpu_relax()`.

Important symbols/configuration: `rust_helper_cpu_relax`.

Dependencies/integration: Spin/wait loops in Rust can use this architecture hint.

Risks: None directly, but use usually implies concurrency-sensitive busy waiting.

Study notes: Small but performance-relevant helper.

## `sources/bpf-next/rust/helpers/property.c`
Purpose: Exposes `fwnode_handle_put()`.

Important symbols/configuration: `rust_helper_fwnode_handle_put`.

Dependencies/integration: Needed for Rust wrappers owning firmware-node references.

Risks: Pure lifetime/refcount concern.

Study notes: Very small ownership bridge.

## `sources/bpf-next/rust/helpers/pwm.c`
Purpose: Exposes PWM chip parent/drvdata helpers.

Important symbols/configuration: `rust_helper_pwmchip_parent`, `pwmchip_get_drvdata`, `pwmchip_set_drvdata`.

Dependencies/integration: Supports Rust PWM driver implementations.

Risks: Drvdata typing and parent-device lifetime remain unsafe/raw.

Study notes: Authorship comment indicates relatively recent subsystem enablement.

## `sources/bpf-next/rust/helpers/rbtree.c`
Purpose: Exposes basic red-black tree link and traversal helpers.

Important symbols/configuration: `rust_helper_rb_link_node`, `rb_first`, `rb_last`.

Dependencies/integration: Intrusive tree support for Rust data structures.

Risks: Tree balancing/insertion invariants are not handled here; only raw primitives are exposed.

Study notes: Expect Rust side to provide ordering/insertion algorithms on top.

## `sources/bpf-next/rust/helpers/rcu.c`
Purpose: Exposes RCU read-side lock/unlock.

Important symbols/configuration: `rust_helper_rcu_read_lock`, `rust_helper_rcu_read_unlock`.

Dependencies/integration: Required for Rust code participating in RCU read-side critical sections.

Risks: Lifetime rules across RCU sections are subtle and not encoded by these helpers alone.

Study notes: Thin wrapper, high semantic weight.

## `sources/bpf-next/rust/helpers/refcount.c`
Purpose: Exposes `refcount_t` init/update helpers.

Important symbols/configuration: `rust_helper_REFCOUNT_INIT`, `refcount_set/inc/dec/dec_and_test`.

Dependencies/integration: Basis for Rust-managed kernel-style refcounted objects.

Risks: Incorrect ownership modeling on the Rust side can still leak or UAF; helper coverage is intentionally limited.

Study notes: `REFCOUNT_INIT` being wrapped as a function return is the noteworthy macro-to-symbol translation.

## `sources/bpf-next/rust/helpers/regulator.c`
Purpose: Optional regulator helpers, emitted only when direct inline implementations are absent.

Important symbols/configuration: Multiple `rust_helper_regulator_*` and `devm_regulator_*` wrappers under `!CONFIG_REGULATOR`.

Dependencies/integration: Rust regulator consumers depend on this fallback surface.

Risks: Strong config dependence; naming can mislead because helpers exist when the config is *not* set. Rust code must follow the same conditions.

Study notes: Like `clk.c`, this file is about compensating for C inline/config structure.

## `sources/bpf-next/rust/helpers/scatterlist.c`
Purpose: Exposes scatterlist DMA accessor and unmap helpers.

Important symbols/configuration: `rust_helper_sg_dma_address`, `sg_dma_len`, `sg_next`, `dma_unmap_sgtable`.

Dependencies/integration: Supports Rust DMA code traversing mapped SG tables.

Risks: Only valid after proper DMA mapping; misuse can read stale or unmapped addresses.

Study notes: Pairs naturally with `dma.c`.

## `sources/bpf-next/rust/helpers/security.c`
Purpose: Optional LSM/security helpers, emitted when `CONFIG_SECURITY` is off and many APIs are inline/stubbed.

Important symbols/configuration: credential secid helpers and Binder LSM hooks under `!CONFIG_SECURITY`.

Dependencies/integration: Lets Rust code call security hooks/stubs consistently across configs.

Risks: Config inversion is easy to misread. Binder-related helpers are security-sensitive even when wrapping stub paths.

Study notes: Another helper file whose main importance is conditional availability.

## `sources/bpf-next/rust/helpers/signal.c`
Purpose: Exposes `signal_pending()`.

Important symbols/configuration: `rust_helper_signal_pending`.

Dependencies/integration: Used by Rust code needing interruptible/wait-loop cancellation checks.

Risks: None beyond scheduler-context correctness.

Study notes: Single helper.

## `sources/bpf-next/rust/helpers/slab.c`
Purpose: Exposes aligned realloc variants for kmalloc/kvmalloc families.

Important symbols/configuration: `rust_helper_krealloc_node_align`, `rust_helper_kvrealloc_node_align`.

Dependencies/integration: These are the C functions used by Rust allocator implementations in `kernel/alloc/allocator.rs`.

Risks: Alignment/size/node semantics directly affect Rust heap object correctness. These are central ABI points between Rust allocators and C mm.

Study notes: Important to read alongside `allocator.rs`, not in isolation.

## `sources/bpf-next/rust/helpers/spinlock.c`
Purpose: Exposes spinlock init/lock/unlock/trylock/assert helpers with config-specific init behavior.

Important symbols/configuration: `rust_helper___spin_lock_init` switches among `__spin_lock_init`, `__raw_spin_lock_init`, or `spin_lock_init` based on `CONFIG_DEBUG_SPINLOCK` and `CONFIG_PREEMPT_RT`; plus lock ops/assert.

Dependencies/integration: Core support for Rust spinlock abstractions and lockdep integration.

Risks: The init path is highly config-sensitive and encodes debug/RT semantics. Any Rust wrapper must preserve non-sleeping context requirements.

Study notes: This is one of the more subtle helper files because init behavior is not uniform.

## `sources/bpf-next/rust/helpers/sync.c`
Purpose: Exposes lockdep key registration/unregistration.

Important symbols/configuration: `rust_helper_lockdep_register_key`, `rust_helper_lockdep_unregister_key`.

Dependencies/integration: Used by Rust synchronization primitives to participate in lockdep.

Risks: Lifetime mismatch of lock class keys can poison lockdep metadata.

Study notes: Very small but important for debug correctness.

## `sources/bpf-next/rust/helpers/task.c`
Purpose: Exposes task/current-user helpers.

Important symbols/configuration: `rust_helper_might_resched`, `get_current`, task refcount helpers, UID/eUID queries, `from_kuid` under `!CONFIG_USER_NS`, current user namespace, `task_tgid_nr_ns`.

Dependencies/integration: Supports Rust task/process/security abstractions.

Risks: Mixes scheduling-context hints, refcounting, and user-namespace-sensitive ID conversion. Config-dependent `from_kuid` availability matters.

Study notes: Broad but shallow helper collection for task introspection.

## `sources/bpf-next/rust/helpers/time.c`
Purpose: Exposes sleep/delay and ktime conversion helpers.

Important symbols/configuration: `fsleep`, `ktime_get_real/boottime/clocktai`, `ktime_to_us/ms`, `udelay`.

Dependencies/integration: Rust timing code can use these without relying on inline C APIs.

Risks: Sleep vs busy-wait differences are significant; misuse affects latency and context safety.

Study notes: The split between `fsleep` and `udelay` is the main behavioral distinction.

## `sources/bpf-next/rust/helpers/uaccess.c`
Purpose: Exposes user-copy helpers, including inline-copy variants when available.

Important symbols/configuration: `rust_helper_copy_from_user`, `copy_to_user`, and `_copy_*` wrappers under `INLINE_COPY_FROM_USER`.

Dependencies/integration: Rust uaccess wrappers rely on these to interact with userspace buffers.

Risks: Extremely safety-critical boundary: bad lengths or pointers become memory corruption or infoleak bugs. Inline-variant availability is config/compiler dependent.

Study notes: Read together with any Rust-side safe wrappers around user buffers.

## `sources/bpf-next/rust/helpers/usb.c`
Purpose: Exposes `interface_to_usbdev()`.

Important symbols/configuration: `rust_helper_interface_to_usbdev`.

Dependencies/integration: Supports Rust USB driver code.

Risks: Pointer lifetime tied to interface/device ownership.

Study notes: Single bridge helper.

## `sources/bpf-next/rust/helpers/vmalloc.c`
Purpose: Exposes aligned `vrealloc` wrapper.

Important symbols/configuration: `rust_helper_vrealloc_node_align`.

Dependencies/integration: Used directly by Rust `Vmalloc` allocator implementation.

Risks: Same allocator ABI sensitivity as `slab.c`; wrong semantics would corrupt all Rust vmalloc-backed allocations.

Study notes: Important mainly because `allocator.rs` treats it as a trusted primitive.

## `sources/bpf-next/rust/helpers/wait.c`
Purpose: Exposes wait-queue entry initialization.

Important symbols/configuration: `rust_helper_init_wait`.

Dependencies/integration: Used by Rust wait-queue/poll abstractions.

Risks: Minimal at helper level.

Study notes: Single helper.

## `sources/bpf-next/rust/helpers/workqueue.c`
Purpose: Exposes work-struct initialization with explicit lockdep map setup.

Important symbols/configuration: `rust_helper_init_work_with_key` manually performs `__init_work`, `WORK_DATA_INIT`, `lockdep_init_map`, `INIT_LIST_HEAD`, and assigns `func`.

Dependencies/integration: Basis for Rust workqueue abstractions needing custom lock class keys.

Risks: Reimplements part of kernel init sequencing inline; if upstream work struct init conventions change, this helper must track them.

Study notes: More than a trivial wrapper; it encodes work item initialization details.

## `sources/bpf-next/rust/helpers/xarray.c`
Purpose: Exposes basic xarray error/init/locking helpers.

Important symbols/configuration: `rust_helper_xa_err`, `xa_init_flags`, `xa_trylock`, `xa_lock`, `xa_unlock`.

Dependencies/integration: Supports Rust wrappers for xarray containers.

Risks: Locking and GFP/init flags must be modeled correctly by Rust side.

Study notes: Helper set is intentionally small; higher-level store/load APIs likely live in Rust or elsewhere.

## `sources/bpf-next/rust/kernel/acpi.rs`
Purpose: Safe-ish Rust abstractions for ACPI device IDs and ACPI driver ID tables.

Important symbols/configuration: `IdTable<T>`, `DeviceId`, unsafe impls of `RawDeviceId` and `RawDeviceIdIndex`, `DeviceId::new`, `acpi_device_table!` macro. `ACPI_ID_LEN` is hardcoded to 16.

Dependencies/integration: Depends on low-level `bindings::acpi_device_id` plus generic `device_id` traits/macros from the Rust kernel crate. `build_assert!` enforces max ID size at compile time.

Risks: `DeviceId::new` assumes NUL-terminated `CStr` input and fixed ACPI field width. Raw trait impls are ABI-critical because they govern layout and driver-data offset interpretation.

Study notes: Good example of turning a raw binding struct into a typed wrapper plus module table metadata macro.

## `sources/bpf-next/rust/kernel/alloc.rs`
Purpose: Top-level Rust kernel allocation API surface, defining flags, NUMA node type, allocator trait, and re-exports of box/vector types.

Important symbols/configuration: `Flags`, `flags::*`, `NumaNode`, unsafe trait `Allocator`, `AllocError`, `dangling_from_layout`. Uses binding constants like `GFP_KERNEL`, `MAX_NUMNODES`, `NUMA_NO_NODE`.

Dependencies/integration: Higher-level allocators/containers (`kbox`, `kvec`) build on this API; low-level implementations live in `alloc/allocator.rs`.

Risks: `Allocator` is unsafe and foundational; wrong implementations break all heap safety. `Flags` is intentionally thin and does not encode context legality.

Study notes: The most important design choice is allocator-as-ZST with static methods, so pointer provenance and behavior are type-level rather than object-level.

## `sources/bpf-next/rust/kernel/alloc/allocator.rs`
Purpose: Implements concrete Rust kernel allocators `Kmalloc`, `Vmalloc`, and `KVmalloc` on top of C realloc-style helpers.

Important symbols/configuration: `ReallocFunc`, `Kmalloc::aligned_layout`, unsafe `Allocator` impls, `Vmalloc::to_page`, `VmallocPageIter` export, KUnit `test_alignment`.

Dependencies/integration: Depends on C helpers exposed in `bindings` (`krealloc_node_align`, `vrealloc_node_align`, `kvrealloc_node_align`, `vmalloc_to_page`) and on page abstractions. `Kmalloc` alignment derives from `ARCH_KMALLOC_MINALIGN`.

Risks: This file is the trust boundary for Rust heap safety. Zero-size semantics, alignment padding, backend-specific guarantees, and page conversion must remain consistent with C allocator behavior.

Study notes: `ReallocFunc::call` is the core abstraction: every allocator funnels through it. `KVmalloc` deliberately normalizes layout like `Kmalloc` because it may choose that backend.

## `sources/bpf-next/rust/kernel/alloc/allocator/iter.rs`
Purpose: Iterator over pages backing a vmalloc allocation.

Important symbols/configuration: `VmallocPageIter<'a>`, `Iterator::next`, `size_hint`, `new`, `size`, `page_count`.

Dependencies/integration: Uses `Vmalloc::to_page` and `page::PAGE_SIZE`; returned items are `page::BorrowedPage<'a>`.

Risks: Safety depends on `buf` being page-aligned, valid for `'a`, and paired with the correct remaining size. Off-by-one and page-count logic are explicitly reasoned about.

Study notes: The iterator walks virtual pages by pointer arithmetic, not via page tables directly; `div_ceil` defines tail-page handling.

## `sources/bpf-next/rust/kernel/alloc/kbox.rs`
Purpose: Rust kernel `Box` implementation parameterized over allocator, with aliases `KBox`, `VBox`, `KVBox`, pinning support, foreign ownership interop, and vmalloc page iteration.

Important symbols/configuration: `Box<T, A>`, `from_raw`, `into_raw`, `new/new_uninit/pin`, `pin_slice`, `drop_contents`, `into_inner`, `ForeignOwnable` impls, `Drop`, `AsPageIter for VBox<T>`.

Dependencies/integration: Builds on the unsafe `Allocator` trait, `Init`/`PinInit`, page iteration, and kernel-specific ownership traits. Uses `Layout::for_value` for unsized drops and supports coercion via `CoercePointee`.

Risks: This is core memory-safety machinery. Raw-pointer conversions, partial initialization paths, drop/free ordering, ZST handling, and foreign-ownership APIs must all remain correct across allocators and DSTs.

Study notes: The main invariant is that the inner pointer is always non-null and allocator-compatible. `pin_slice` and `ForeignOwnable` are the most subtle parts beyond ordinary `Box` allocation/drop behavior.
