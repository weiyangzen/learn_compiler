## `sources/bpf-next/rust/kernel/irq/request.rs`
- Purpose: safe Rust wrappers for `request_irq`/`request_threaded_irq`, centered on `IrqRequest`, `Registration<T: Handler>`, and `ThreadedRegistration<T: ThreadedHandler>`, with `IrqReturn`/`ThreadedIrqReturn` mirroring C `irqreturn_t` values.
- Important symbols: `Handler` and `ThreadedHandler` traits define hard-IRQ and threaded callbacks; `RegistrationInner` stores `irq` plus the `cookie` passed to C and frees it in `PinnedDrop`; `try_synchronize`/`synchronize` expose `synchronize_irq`.
- Dependencies/integration: depends on `Device<Bound>`, `Devres`, `Flags`, `Arc`, `Box`, pin-init, and `bindings::{request_irq, request_threaded_irq, free_irq}`; the `cookie` is a stable pointer to the pinned Rust registration object, so this module is the Rust IRQ registration bridge for device drivers.
- Risks/study notes: correctness relies on pinning and the invariant that callback cookies always point at still-live registrations; callbacks assume device unbind cannot race because IRQ removal happens first; `unsafe fn IrqRequest::new` pushes IRQ validity checking to callers; there is a visible typo in the invariant comment (`ìrq`).

## `sources/bpf-next/rust/kernel/jump_label.rs`
- Purpose: exposes static-key branching to Rust via `static_branch_unlikely!`, mapping to either `static_key_count` or arch-specific inline asm depending on `CONFIG_JUMP_LABEL`.
- Important symbols/config: `arch_static_branch!` is only built under `CONFIG_JUMP_LABEL`; it includes generated assembly from `$(OBJTREE)/rust/kernel/generated_arch_static_branch_asm.rs`; `bool_to_int` exists purely to constrain asm const arguments to real booleans.
- Dependencies/integration: tightly coupled to kernel `static_key` C definitions and generated build artifacts; this is build- and arch-sensitive plumbing rather than general application logic.
- Risks/study notes: macro use is explicitly unsafe because the key must be a real C-defined static key of the stated type/field layout; build failures are likely if the generated asm file is missing or mismatched with target config/arch.

## `sources/bpf-next/rust/kernel/kunit.rs`
- Purpose: KUnit-facing Rust test support: printk-backed logging, assertion macros (`kunit_assert!`, `kunit_assert_eq!`), suite/case builders, and `in_kunit_test()`.
- Important symbols/config: `err`/`info` are `CONFIG_PRINTK`-gated; `kunit_assert!` synthesizes static `kunit_loc`/`kunit_unary_assert` records and calls `__kunit_do_failed_assertion` plus `__kunit_abort`; `kunit_unsafe_test_suite!` emits linker-section registration data.
- Dependencies/integration: depends on low-level `bindings` for KUnit and printk, `CStr` helpers, and proc-macro-generated test code (`#[kunit_tests(...)]`); this is the Rust-side ABI glue that lets generated Rust tests look like native KUnit suites.
- Risks/study notes: failed assertions abort through C without Rust unwinding/destructor execution, and the file explicitly documents UB-adjacent concerns around foreign unwind behavior; `kunit_assert_eq!` currently degrades to a boolean equality check instead of type-specific binary assertion formatting.

## `sources/bpf-next/rust/kernel/lib.rs`
- Purpose: crate root for the Rust kernel support library; defines feature gates, exports modules, core traits (`Module`, `InPlaceModule`, `ModuleMetadata`), `ThisModule`, panic handling, and utility macros like `container_of!` and `asm!`.
- Important symbols/config: many submodules are `CONFIG_*`-gated; `compile_error!` enforces `CONFIG_RUST`; `panic` calls `BUG()` outside `testlib`; `file_from_location` selects among compiler-dependent APIs with `CONFIG_RUSTC_HAS_FILE_*`.
- Dependencies/integration: this is the top-level integration surface for Rust-in-kernel code, re-exporting `bindings`, `macros`, `uapi`, `ffi`, and all wrapped subsystems.
- Risks/study notes: unstable feature usage is explicit and central to the crate’s build contract; `container_of!` is safe only when both pointers stay within one allocation; `InPlaceModule` converts a `Module` impl into pin-init by writing directly into a provided slot.

## `sources/bpf-next/rust/kernel/list.rs`
- Purpose: intrusive linked-list implementation built around unique `ListArc<T, ID>` ownership of per-node link state, with safe-ish APIs for push/pop, cursor editing, iteration, and list concatenation.
- Important symbols: `List<T, ID>`, unsafe trait `ListItem<ID>`, intrusive link holders `ListLinks` and `ListLinksSelfPtr`, read iterator `Iter`, mutating `Cursor`, and `CursorPeek`; examples show both concrete types and trait-object lists.
- Dependencies/integration: depends on `ListArc`, `ArcBorrow`, `Opaque`, pin-init, and helper macros from submodules; it is designed to integrate with refcounted kernel objects that need intrusive membership without separate allocation.
- Risks/study notes: soundness rests on `ListItem`’s alternation rules for `prepare_to_insert`/`post_remove` and on exclusive ownership of link fields by exactly one `ListArc`; `remove(&mut self, item: &T)` is marked unsafe and warns about misuse with `mem::take`; strict-provenance concerns are explicitly handled in pointer rewrites.

## `sources/bpf-next/rust/kernel/list/arc.rs`
- Purpose: defines `ListArc<T, ID>`, the unique refcounted capability that owns a node’s list-link permission, plus tracking traits/macros (`ListArcSafe`, `TryNewListArc`, `impl_list_arc_safe!`) and the `AtomicTracker` implementation.
- Important symbols: conversions from `UniqueArc`/`Pin<UniqueArc>` establish tracking before transmuting to `ListArc`; `pair_from_unique` supports two disjoint IDs; `try_from_arc*` relies on `TryNewListArc`; `into_raw`/`from_raw` preserve “tracking thinks a ListArc exists”.
- Dependencies/integration: built on `Arc`, `UniqueArc`, pinning, atomic flags, and compile-time ID separation; this is the ownership primitive that makes `list.rs`’s intrusive aliasing rules workable.
- Risks/study notes: all `transmute_*` paths are correctness-critical and assume tracking state matches reality; the design tolerates false positives in tracking but never false negatives; `AtomicTracker` uses acquire/release ordering so destruction of an older `ListArc` happens-before creation of a new one.

## `sources/bpf-next/rust/kernel/list/arc_field.rs`
- Purpose: `ListArcField<T, ID>` gives a field whose access is logically owned by a specific `ListArc`, with helper macro `define_list_arc_field_getter!` for ergonomic getters on `ListArc<Self>`.
- Important symbols: `UnsafeCell<T>` stores the field; `get_mut` supports initialization via `UniqueArc`; `assert_ref` and `assert_mut` are unsafe assertions that the caller holds shared/exclusive `ListArc` access.
- Dependencies/integration: tightly coupled to `ListArc` ownership discipline; intended for refcounted structs that want one refcounted pointer flavor to have privileged access to interior state.
- Risks/study notes: all safety comes from external aliasing guarantees, not internal synchronization; misuse of generated getters outside the intended `ListArc` context would break Rust aliasing rules.

## `sources/bpf-next/rust/kernel/list/impl_list_item_mod.rs`
- Purpose: macro/trait scaffolding for implementing `ListItem` safely, covering both direct `ListLinks` fields and `ListLinksSelfPtr` trait-object cases.
- Important symbols: unsafe helper traits `HasListLinks` and `HasSelfPtr`; macros `impl_has_list_links!`, `impl_has_list_links_self_ptr!`, and `impl_list_item!`; the generated `ListItem` impls provide `view_links`, `view_value`, `prepare_to_insert`, and `post_remove`.
- Dependencies/integration: depends on `container_of!`, `ListLinks`, `ListLinksSelfPtr`, and `Opaque`; these macros are the intended user-facing path for hooking custom types into `List`.
- Risks/study notes: correctness relies on field paths being pure field access with no pointer chasing; `ListLinksSelfPtr` implementations write/read a stored self-pointer during insertion/removal, so ordering and exclusivity assumptions from `ListItem` are especially important.

## `sources/bpf-next/rust/kernel/maple_tree.rs`
- Purpose: Rust wrapper for Linux maple trees, with `MapleTree<T>` for non-overlapping ranges, `MapleTreeAlloc<T>` for allocator-style placement, lock guard support, and `MaState` iteration.
- Important symbols: `insert`/`insert_range`, `erase`, `lock`, `MapleGuard::load`, `MaState::find`, plus error wrappers `InsertError{Kind}` and `AllocError{Kind}`; `to_maple_range` converts Rust `RangeBounds` into inclusive kernel bounds.
- Dependencies/integration: depends on `ForeignOwnable` to move owned Rust values into/out of C tree storage, `Opaque<bindings::maple_tree>`, spinlocks, and raw maple APIs such as `mtree_insert_range`, `mtree_alloc_range`, and `mas_find`.
- Risks/study notes: drop walks the tree and frees Rust-owned entries before `mtree_destroy`; `free_all_entries` deliberately destroys payloads without removing nodes and is only valid during teardown; range conversion is easy to misuse because exclusive bounds and empty ranges can fail with `InvalidRequest`.

## `sources/bpf-next/rust/kernel/miscdevice.rs`
- Purpose: miscdevice registration and Rust vtable glue for file operations, centered on `MiscDeviceRegistration<T>` and the `MiscDevice` trait.
- Important symbols: `MiscDeviceOptions::into_raw` builds `struct miscdevice`; `register` pins/registers it; `device()` exposes `this_device`; `MiscdeviceVTable<T>` adapts Rust trait methods into C `file_operations`, with optional methods selected via `#[vtable]`-generated `HAS_*` flags.
- Dependencies/integration: integrates `Device`, `File`, `Kiocb`, `IovIter*`, `VmaNew`, `SeqFile`, and `ForeignOwnable`; the open path first sees C’s miscdevice pointer, then swaps `file.private_data` to driver-owned Rust private data.
- Risks/study notes: private-data type changes across `open`, so every later callback must cast consistently; registration lifetime depends on pinning plus `misc_deregister` in `PinnedDrop`; driver authors need to respect mmap/ioctl/read/write calling contexts and ownership conventions of `Ptr`.

## `sources/bpf-next/rust/kernel/mm.rs`
- Purpose: wrappers for `mm_struct` with explicit refcount semantics: `Mm` for `mmgrab` ownership and `MmWithUser` for nonzero `mm_users`/`mmget` ownership, plus read-lock guards for VM lookup.
- Important symbols/config: `AlwaysRefCounted` impls map to `mmgrab`/`mmdrop` and `mmget`/`mmput`; `mmget_not_zero` upgrades `&Mm` to `ARef<MmWithUser>`; `lock_vma_under_rcu` is `CONFIG_PER_VMA_LOCK`-gated; `mmap_read_lock`/`trylock` return `MmapReadGuard`.
- Dependencies/integration: works with `ARef`, `virt::VmaRef`, and C mm locking APIs; this module is the lifetime/lock façade other Rust MM abstractions build on.
- Risks/study notes: destructor of `ARef<Mm>`/`ARef<MmWithUser>` may sleep; `NotThreadSafe` on guards encodes same-thread unlock requirements; callers must distinguish “refcounted mm object exists” from “mm_users is nonzero and VMA access is legal”.

## `sources/bpf-next/rust/kernel/mm/mmput_async.rs`
- Purpose: alternate wrapper `MmWithUserAsync` identical to `MmWithUser` except refcount release uses `mmput_async`, making `ARef` destruction safe in atomic context.
- Important symbols/config: only built with `CONFIG_MMU`; `MmWithUser::into_mmput_async` is a zero-cost raw-pointer cast between compatible `ARef` types.
- Dependencies/integration: depends directly on `MmWithUser`, `ARef`, and `bindings::mmput_async`; this is a niche adaptation for callers with context constraints around sleeping destructors.
- Risks/study notes: safety depends entirely on layout/invariant compatibility between `MmWithUser` and `MmWithUserAsync`; semantics differ only at drop time, so misuse is mostly about choosing the wrong refcount flavor for the calling context.

## `sources/bpf-next/rust/kernel/mm/virt.rs`
- Purpose: VMA access/configuration layer with read-only `VmaRef`, `VM_MIXEDMAP`-qualified `VmaMixedMap`, and initialization-time `VmaNew`.
- Important symbols: `VmaRef` exposes `mm`, `flags`, `start`, `end`, `zap_vma_range`, and `as_mixedmap_vma`; `VmaMixedMap::vm_insert_page` requires `VM_MIXEDMAP`; `VmaNew` mutates flags during `f_ops->mmap()` setup and can clear `VM_MAY*` permissions conditionally.
- Dependencies/integration: depends on `MmWithUser`, `Page`, and raw `vm_area_struct` bindings; designed to be used by mmap-capable drivers, including the `MiscDevice::mmap` hook.
- Risks/study notes: `update_flags` is only safe during initial setup; some flag changes are irreversible by design (`VM_MAYREAD/WRITE/EXEC` clears); `zap_vma_range` silently returns on overflow/out-of-bounds instead of reporting an error.

## `sources/bpf-next/rust/kernel/module_param.rs`
- Purpose: module parameter parsing/storage for Rust modules, with `ModuleParam`, `ModuleParamAccess<T>`, `KernelParam`, and generated `kernel_param_ops` statics for integer types.
- Important symbols: `set_param<T>` parses a C string into `T` and populates a `SetOnce<T>`; `ModuleParamAccess::value()` returns configured or default value; `make_param_ops!` emits one `kernel_param_ops` per supported type.
- Dependencies/integration: depends on `BStr`, `CStr`, `SetOnce`, `bindings::kernel_param`, and integer parsing traits; intended to be instantiated indirectly by the `module!` macro expansion.
- Risks/study notes: current design assumes read-only/no-sysfs-readable parameters and leans on that for exclusive initialization-time access; `ModuleParam` is constrained to `Copy` to avoid teardown unsoundness; repeated population returns `EEXIST`.

## `sources/bpf-next/rust/kernel/net.rs`
- Purpose: top-level networking module shell.
- Important symbols/config: only exports `phy` when `CONFIG_RUST_PHYLIB_ABSTRACTIONS` is enabled.
- Dependencies/integration: acts as a namespace gate, not a substantive implementation unit.
- Risks/study notes: any consumer of `kernel::net::phy` is config-dependent; there is no fallback content here when the config is off.

## `sources/bpf-next/rust/kernel/net/phy.rs`
- Purpose: Rust PHYLIB abstraction for PHY devices and drivers, including device wrappers, register helpers, driver vtable generation, registration, IDs, and a `module_phy_driver!` macro.
- Important symbols: `Device` wraps `phy_device`; enums `DeviceState` and `DuplexMode` map selected PHY state; `Driver` is the user trait; `create_phy_driver<T>()` builds static `phy_driver`; `Registration` calls `phy_drivers_register/unregister`; `DeviceId` and `module_phy_driver!` tie driver registration to module device tables.
- Dependencies/integration: depends on `bindings`, `device::Device`, `device_id::RawDeviceId`, `reg` submodule, and module infrastructure; this is the Rust-side ABI glue for PHY drivers in the networking stack.
- Risks/study notes: many methods rely on caller context guarantees about `phy_device->lock` or equivalent C-side serialization rather than Rust types; unknown `phy_state` values collapse to `DeviceState::Error`; the generated module macro uses a `static mut DRIVERS` array pinned in place for C registration.

## `sources/bpf-next/rust/kernel/net/phy/reg.rs`
- Purpose: typed PHY register access abstraction spanning Clause 22 (`C22`) and Clause 45 (`C45`/`Mmd`) register spaces via a sealed `Register` trait.
- Important symbols: `C22` defines common standard register constants plus compile-time-checked vendor register creation; `Mmd` enumerates Clause 45 devices; `C45::new` pairs device and register number; each type implements `read`, `write`, and `read_status`.
- Dependencies/integration: depends on `phy::Device`, `uapi` MDIO constants, `build_assert!`, and raw mdiobus/PHYLIB register accessors; `Device::read`/`write`/`genphy_read_status` delegate through this trait.
- Risks/study notes: register access mutably borrows `Device` because reads can update stats/state; Clause 22 vendor-register range is enforced at compile time; all operations are thin FFI wrappers, so hardware semantics and bus validity are outside Rust’s checks.

## `sources/bpf-next/rust/kernel/num.rs`
- Purpose: lightweight numeric traits/markers extending core integer typing in the kernel crate.
- Important symbols: marker enums `Unsigned` and `Signed`; trait `Integer` captures arithmetic/bitwise capabilities plus associated `Signedness` and `BITS`; macro `impl_integer!` covers all primitive integer types.
- Dependencies/integration: re-exports `bounded::*` from a sibling module and otherwise depends only on `core::ops`; this is foundational trait plumbing for generic numeric code elsewhere in the crate.
- Risks/study notes: intentionally minimal and compile-time only; there is no runtime behavior here, but generic bounds depending on `Integer` also require a large set of operator traits.
