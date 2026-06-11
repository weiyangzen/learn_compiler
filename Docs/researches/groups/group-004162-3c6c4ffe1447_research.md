## `sources/bpf-next/rust/kernel/alloc/kvec.rs`
Purpose: kernel-owned `Vec<T, A>` for Rust with allocator parameterization (`Kmalloc`, `Vmalloc`, `KVmalloc`), plus `kvec!` macro and aliases `KVec`, `VVec`, `KVVec`. Core state is `ptr: NonNull<T>`, `layout: ArrayLayout<T>`, `len`, with explicit invariants for ZSTs, capacity, and allocator provenance.
Important symbols: allocation/growth via `reserve`, raw reconstruction via `from_raw_parts`/`into_raw_parts`, mutation helpers `inc_len`/`dec_len`, iterator types `IntoIter` and `DrainAll`, slice trait impls, and a temporary `KVVec::shrink_to` specialized path that distinguishes kmalloc-backed vs vmalloc-backed allocations and deep-copies vmalloc data when page savings justify it.
Dependencies/integration: relies on allocator traits and `ArrayLayout`, uses page APIs for `VVec` page iteration and `KVVec::shrink_to`, and exposes behavior through trait impls so the type can substitute for slices in much of the kernel Rust surface. KUnit tests cover `retain` exhaustively and multiple `shrink_to` scenarios.
Risks/study notes: this file is dominated by unsafe length/pointer manipulation, so the key study path is preserving initialization and ownership around `ptr::copy`, `ptr::read`, `dec_len`, and iterator/drop behavior. `retain` is order-destroying because it uses `swap`, `reserve` doubles capacity and rejects ZST growth, and `IntoIter::collect` is a kernel-specific replacement for `FromIterator` because allocation errors/flags must remain explicit.

## `sources/bpf-next/rust/kernel/alloc/kvec/errors.rs`
Purpose: small error layer for capacity/index-sensitive `Vec` operations that do not allocate: `PushError<T>`, `RemoveError`, and `InsertError<T>`.
Important symbols: all errors implement `fmt::Debug`; `InsertError` distinguishes `IndexOutOfBounds` from `OutOfCapacity`, while `PushError` and `InsertError` preserve the rejected element for recovery.
Dependencies/integration: converts to kernel `Error` via `From<...> for Error`, always mapping to `EINVAL` rather than `ENOMEM`, which matches the semantic that the vector is full or the index is invalid, not that the system allocator failed.
Risks/study notes: callers must not collapse these into generic allocation failures; the element-preserving error types are part of the API contract for no-realloc insertion/push paths.

## `sources/bpf-next/rust/kernel/alloc/layout.rs`
Purpose: `ArrayLayout<T>` is a stricter layout helper for `[T; len]`, encoding the invariant `len * size_of::<T>() <= isize::MAX`.
Important symbols: `empty`, checked `new`, unsafe `new_unchecked`, `len`, `is_empty`, `size`, and `From<ArrayLayout<T>> for core::alloc::Layout`.
Dependencies/integration: used by `kvec` to validate capacities and convert element counts into allocator-compatible byte layouts.
Risks/study notes: the entire safety story for vector capacity math depends on this type; `size()` itself is unchecked multiplication, so it is only sound because constructors enforce the invariant up front.

## `sources/bpf-next/rust/kernel/auxiliary.rs`
Purpose: Rust binding layer for the Linux auxiliary bus, covering auxiliary driver registration, device IDs, device wrapper types, and auxiliary device registration lifetime.
Important symbols: `Adapter<T: Driver>` bridges the generic Rust `Driver` trait into C driver registration; `DeviceId` builds `modname.name` identifiers and supports `RawDeviceId`/index extraction; `Device<Ctx>` wraps `struct auxiliary_device`; `Registration` owns dynamic auxiliary-device add/remove.
Dependencies/integration: plugs into generic kernel driver infrastructure (`driver::DriverLayout`, `RegistrationOps`), device core abstractions, `Devres`, `ThisModule`, and C callbacks `__auxiliary_driver_register`, `auxiliary_device_init/add/delete/uninit`. `module_auxiliary_driver!` and `auxiliary_device_table!` are the Rust-facing declaration macros.
Risks/study notes: probe/remove correctness depends on `drvdata` being set exactly once and recovered with the expected type; `Registration::new` intentionally leaks the `KBox` after C init and relies on `Device::release` to reclaim memory. The root study target is ownership transfer between Rust-managed allocations and C-managed device lifetimes.

## `sources/bpf-next/rust/kernel/bitmap.rs`
Purpose: Rust API over Linux bitmap primitives, split into borrowed `Bitmap` and owned `BitmapVec`, with inline representation for small bitmaps and heap allocation for larger ones.
Important symbols: unsafe constructors `from_raw`/`from_raw_mut`, inline-vs-pointer `BitmapRepr`, hardened bounds macros `bitmap_assert`/`bitmap_assert_return`, owned constructor `BitmapVec::new`, and operations like `set_bit`, `set_bit_atomic`, `clear_bit`, `copy_and_extend`, `next_bit`, `next_zero_bit`, `last_bit`.
Dependencies/integration: delegates almost everything to C bitmap helpers in `bindings`; behavior changes with `CONFIG_RUST_BITMAP_HARDENED`, `CONFIG_64BIT`, `CONFIG_CPUMASK_OFFSTACK`, and optional benchmark config for `fill_random`. KUnit tests cover borrow semantics, allocation, bounds handling, and search/copy behavior.
Risks/study notes: `Bitmap` is a ZST/slice-metadata trick over raw `unsigned long` storage, so the unsafe raw constructors are central. Non-hardened mode silently logs and returns on OOB mutation instead of panicking; atomic and non-atomic mutation must not be mixed unsafely.

## `sources/bpf-next/rust/kernel/bits.rs`
Purpose: compile-time and runtime-safe bit-mask helpers matching `bits.h`, generated for `u64`, `u32`, `u16`, and `u8`.
Important symbols: `checked_bit_*` and `bit_*` from `impl_bit_fn!`, plus `genmask_checked_*` and `genmask_*` from `impl_genmask_fn!`; compile-time variants use `build_assert!` to reject invalid bit positions/ranges.
Dependencies/integration: depends on `build_assert` behavior and `macros::paste` for symbol generation; intended as small pure helpers usable across kernel Rust code.
Risks/study notes: checked variants return `Option`, compile-time variants intentionally fail the build for invalid constants. The mask formula `(high | (high - 1)) & !(low - 1)` is the key implementation detail worth remembering.

## `sources/bpf-next/rust/kernel/block.rs`
Purpose: tiny surface module for block-layer constants and namespace exposure of `mq`.
Important symbols: `SECTOR_MASK`, `SECTOR_SHIFT`, `SECTOR_SIZE`, `PAGE_SECTORS_SHIFT`.
Dependencies/integration: values come directly from `bindings`; this is a convenience bridge for Rust block drivers.
Risks/study notes: no logic here; mostly useful as the stable Rust entrypoint for block constants.

## `sources/bpf-next/rust/kernel/block/mq.rs`
Purpose: top-level blk-mq Rust module that organizes the generic block-device abstractions and explains the ownership model for requests.
Important symbols: re-exports `Operations`, `Request`, `TagSet`, and nested `gen_disk`.
Dependencies/integration: this file is documentation-heavy glue over `gen_disk.rs`, `operations.rs`, `request.rs`, and `tag_set.rs`.
Risks/study notes: the important conceptual constraint is the extra Rust-side refcounting on `Request` while I/O is in flight; that assumption drives the rest of the submodule design.

## `sources/bpf-next/rust/kernel/block/mq/gen_disk.rs`
Purpose: builder and owner for `struct gendisk` instances backed by blk-mq.
Important symbols: `GenDiskBuilder` fields (`rotational`, logical/physical block sizes, `capacity_sectors`), block-size validator, `build`, and owning `GenDisk<T>` that keeps the `TagSet` alive.
Dependencies/integration: allocates disks through `__blk_mq_alloc_disk`, installs a static `block_device_operations` table, writes the disk name with `NullTerminatedFormatter`, sets capacity, and publishes through `device_add_disk`.
Risks/study notes: `queue_data` crosses into C through `ForeignOwnable::into_foreign` and is recovered only on `GenDisk` drop; `ScopeGuard` is used to avoid leaks on mid-build failure. `owner` in `block_device_operations` is currently `NULL` with a TODO, so module ownership semantics are not fully modeled yet.

## `sources/bpf-next/rust/kernel/block/mq/operations.rs`
Purpose: converts an `Operations` trait impl into a C `blk_mq_ops` vtable and handles the Rust/C callback boundary.
Important symbols: trait `Operations` with required `queue_rq`, `commit_rqs`, `complete`, optional `poll`; `OperationsVTable<T>` callback set; `init_request_callback` initializes per-request Rust refcount state in private data.
Dependencies/integration: talks to `Request`, `RequestDataWrapper`, `ARef`, `ForeignOwnable`, and blk-mq C callbacks. `queue_rq_callback` is the critical path: it seeds request refcount state, constructs `ARef<Request<T>>`, borrows queue data, and calls `Request::start_unchecked`.
Risks/study notes: correctness depends on the four-state request ownership protocol described across this file and `request.rs`. Any mismatch between C request lifetime and Rust refcount transitions would break soundness; `queue_rq_callback` and `complete_callback` are the main places to study.

## `sources/bpf-next/rust/kernel/block/mq/request.rs`
Purpose: Rust wrapper for blk-mq `struct request` with explicit Rust-side refcounting in the request private-data area.
Important symbols: `Request<T>`, `RequestDataWrapper { refcount }`, `aref_from_raw`, `start_unchecked`, `try_set_end`, `end_ok`, `complete`, `wrapper_ptr`, and `AlwaysRefCounted` impl.
Dependencies/integration: used by blk-mq operations and tag-set plumbing; relies on `bindings::blk_mq_rq_to_pdu`, `blk_mq_start_request`, `blk_mq_end_request`, and remote completion helpers.
Risks/study notes: the refcount state machine is the core ABI contract: `0` block layer owns, `1` Rust owns/no `ARef`, `2+` active `ARef`s. `end_ok` only succeeds when it can atomically transition `2 -> 0`; otherwise completion must defer because another `ARef` exists.

## `sources/bpf-next/rust/kernel/block/mq/tag_set.rs`
Purpose: pinned wrapper for `struct blk_mq_tag_set`.
Important symbols: `TagSet<T>`, `TagSet::new`, `raw_tag_set`, and pinned drop calling `blk_mq_free_tag_set`.
Dependencies/integration: builds a C tag set with `OperationsVTable::<T>::build()`, queue depth/count parameters, and `cmd_size = size_of::<RequestDataWrapper>()` so each C request has enough private data for Rust bookkeeping.
Risks/study notes: `struct blk_mq_tag_set` contains list linkage and must stay pinned; the safety-critical detail is matching `cmd_size` with the request-private wrapper expected by `request.rs` and `operations.rs`.

## `sources/bpf-next/rust/kernel/bug.rs`
Purpose: configuration-sensitive macros for Linux WARN/BUG metadata emission from Rust.
Important symbols: multiple `warn_flags!` definitions selected by arch/config, `bugflag_taint`, and public `warn_on!`.
Dependencies/integration: uses inline asm plus generated architecture-specific snippets on most architectures, falls back to `warn_slowpath_fmt` on UML and `WARN_ON(true)` on ARM/LoongArch. Integrates with kernel tainting via `TAINT_WARN`.
Risks/study notes: behavior is highly config-dependent; `warn_on!` returns the evaluated condition like C `WARN_ON`. The asm variants are about encoding metadata into the expected ELF sections, not runtime formatting.

## `sources/bpf-next/rust/kernel/build_assert.rs`
Purpose: central build-time assertion API: `static_assert!`, `const_assert!`, `build_assert!`, and `build_error!`.
Important symbols: re-exports, the three macro levels, and detailed documentation about when each is appropriate.
Dependencies/integration: widely reused by other files here (`bits.rs`, `cpufreq.rs`) to enforce compile-time invariants that may depend on generics or values.
Risks/study notes: `build_assert!` is the least robust and may fail via optimizer/linker behavior if the compiler cannot prove the bad path unreachable; prefer `static_assert!` or `const_assert!` when possible.

## `sources/bpf-next/rust/kernel/clk.rs`
Purpose: clock abstractions centered on `Hertz` plus optional `Clk`/`OptionalClk` wrappers when `CONFIG_COMMON_CLK` is enabled.
Important symbols: `Hertz` conversion helpers (`from_khz/mhz/ghz`, `as_*`), `Clk::get`, enable/disable/prepare APIs, rate getters/setters, and `OptionalClk` as a deref wrapper over `Clk`.
Dependencies/integration: `Hertz` is used by other subsystems here, notably `cpufreq.rs`; `Clk` bridges to the Linux common clock framework through `clk_get`, `clk_prepare_enable`, `clk_set_rate`, and `clk_put`.
Risks/study notes: `Hertz` constructors multiply without overflow checks. `OptionalClk` still wraps a `Clk`; “optional” means the C API may legitimately return `NULL`/no-resource semantics, not that methods are no-ops.

## `sources/bpf-next/rust/kernel/configfs.rs`
Purpose: large Rust abstraction layer for configfs subsystems, groups, attributes, and static attribute table generation.
Important symbols: `Subsystem<Data>`, `Group<Data>`, unsafe `HasGroup<Data>`, `GroupOperations`, `AttributeOperations`, `Attribute`, `AttributeList`, `ItemType`, and the `configfs_attrs!` macro that generates static attribute objects/list/type descriptors.
Dependencies/integration: wraps configfs C callbacks for `make_group`, `drop_item`, `show`, `store`, registration/unregistration, and item release; integrates with `Arc`, pin-init, `ThisModule`, `PAGE_SIZE`, and C item/group type tables.
Risks/study notes: the file is heavy on pointer recovery via `container_of!`, root-vs-child group distinction, and ownership transfer through `Arc::into_raw`/`Arc::from_raw`. The macro-generated static state is central: studying `configfs_attrs!` expansion is necessary to understand how attribute IDs map to `AttributeOperations` impls.

## `sources/bpf-next/rust/kernel/cpu.rs`
Purpose: CPU identity helpers and CPU-device lookup.
Important symbols: `nr_cpu_ids()`, `CpuId` with checked/unchecked constructors, `CpuId::current()`, conversions to `u32`/`i32`, and unsafe `from_cpu`.
Dependencies/integration: reads either constant `NR_CPUS` or runtime `bindings::nr_cpu_ids`; `from_cpu` bridges into device-core `Device` using `get_cpu_device`.
Risks/study notes: `CpuId::current()` is explicitly unstable with respect to migration/preemption. `from_cpu` is unsafe because CPU-device memory is not freed on hot-unplug, so lifetime issues shift to the caller.

## `sources/bpf-next/rust/kernel/cpufreq.rs`
Purpose: comprehensive Rust binding for cpufreq drivers, policies, tables, relations, and driver registration.
Important symbols: `Relation`, `PolicyData`, `Table`/`TableIndex`, `TableBuilder`/`TableBox`, `Policy`, `Driver` trait, and `Registration<T>` with a generated `bindings::cpufreq_driver` vtable. `Policy` exposes many direct field wrappers (`min/max/cur`, freq table, CPU mask, fast-switch flags, transition latency, private data).
Dependencies/integration: ties together `clk::Hertz`, `cpu::CpuId`, `cpumask`, `Device`, `ForeignOwnable`, `devres`, and many cpufreq C helpers. `Registration::new_foreign_owned` lets platform drivers bind cpufreq lifetime to device resources.
Risks/study notes: many APIs are thin field-level wrappers over mutable C structs, so lifetime assumptions matter more than logic. `Policy::set_clk` and `Policy::set_freq_table` are unsafe because C keeps borrowed raw pointers; `set_data`/`clear_data` govern driver private ownership and must stay paired with init/exit callbacks.

## `sources/bpf-next/rust/kernel/cpumask.rs`
Purpose: wrappers for borrowed `Cpumask` and owned `CpumaskVar`.
Important symbols: raw constructors, mutators `set`/`clear`, queries `test`, `empty`, `full`, `weight`, `copy`, and `CpumaskVar::{new_zero,new,try_clone}` with `Deref`/`DerefMut` to `Cpumask`.
Dependencies/integration: delegates to kernel cpumask C helpers and depends on `CpuId`; representation changes under `CONFIG_CPUMASK_OFFSTACK` between heap-backed pointer and inline storage.
Risks/study notes: naming differs from common kernel expectations because `set`/`clear` are non-atomic wrappers over `__cpumask_*` functions. `CpumaskVar::new` is unsafe because it may return uninitialized storage unless the caller initializes before use.

## `sources/bpf-next/rust/kernel/cred.rs`
Purpose: minimal refcounted wrapper around `struct cred`.
Important symbols: `Credential`, unsafe `from_ptr`, `as_ptr`, `get_secid`, `euid`, and `AlwaysRefCounted` impl using `get_cred`/`put_cred`.
Dependencies/integration: interfaces with kernel security hooks and `task::Kuid`.
Risks/study notes: this file assumes credential immutability for field reads like `euid`; the wrapper is intentionally narrow and safe primarily because ownership is entirely delegated to the kernel credential refcount.
