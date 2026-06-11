## `sources/bpf-next/rust/kernel/debugfs.rs`
- Purpose: high-level Rust DebugFS API for owned directories/files (`Dir`, `File<T>`) and lifetime-tied directory scopes (`Scope<T>`, `ScopedDir`).
- Important symbols/config: heavy `CONFIG_DEBUG_FS` gating; `Dir::create_file` centralizes file construction via `Scope<T>` plus `FileOps<T>`; `Scope<T>` is pinned so attached data never moves before DebugFS entries are removed; `ScopedDir` creates non-owning entries tied to a parent scope.
- Dependencies: delegates behavior to `traits` (`Writer`, `Reader`, `BinaryWriter`, `BinaryReader`), `callback_adapters`, `file_ops`, and `entry`; uses `Arc<Entry>` to keep parent dentries alive and `UserSliceReader` for write callbacks.
- Integration role: primary user-facing layer for kernel Rust code to expose structured DebugFS trees, either with owned file data or scoped references into a shared backing object.
- Risks/study notes: silent failure is deliberate when parent `Arc<Entry>` allocation fails or DebugFS is disabled; drop order in `Scope<T>` is load-bearing (`_entry` before `data`); several safe-but-hidden APIs (`scoped_dir`, `ScopedDir::new`) are footguns because leaking extracted entries prevents cleanup.

## `sources/bpf-next/rust/kernel/debugfs/callback_adapters.rs`
- Purpose: zero-cost adapters that let callers supply read/write behavior as non-capturing callbacks instead of implementing `Reader`/`Writer` directly.
- Important symbols/config: unsafe `Adapter` trait enables `FileOps<T>::adapt()` to reinterpret adapter-wrapped types as their inner layout; `WritableAdapter<D, W>` adds `Reader`; `FormatAdapter<D, F>` adds `Writer`; `NoWriter<D>` preserves layout for write-only callback cases.
- Dependencies: depends on `Writer`, `Reader`, `fmt`, `UserSliceReader`, and `Deref`; consumed by `debugfs.rs` and `file_ops.rs`.
- Integration role: bridges API ergonomics and static file-op tables, allowing file-op vtables to be defined for adapter types and then cast back to backing data types.
- Risks/study notes: correctness depends on `#[repr(transparent)]` layout and the “callback type is inhabited ZST” invariant; `materialize_zst` is unsafe and only sound because callers promise function-item/non-capturing-closure types.

## `sources/bpf-next/rust/kernel/debugfs/entry.rs`
- Purpose: minimal owned wrapper around raw DebugFS dentries, handling creation and `debugfs_remove` on drop.
- Important symbols/config: `Entry<'a>` stores raw `*mut dentry`, optional owning parent `Arc<Entry<'static>>`, and a lifetime marker for non-owning parent relationships; constructors split into dynamic owned forms (`dynamic_dir`, `dynamic_file`) and borrowed-lifetime forms (`dir`, `file`).
- Dependencies: raw bindings `debugfs_create_dir`, `debugfs_create_file_full`, `debugfs_remove`; tied to `FileOps<T>` and `Arc`.
- Integration role: low-level lifetime anchor under `Dir`, `Scope`, and `ScopedDir`; all higher APIs rely on `Entry` for actual filesystem node ownership.
- Risks/study notes: type invariant allows null and error pointers in addition to live dentries, so callers must not assume success from creation; destructor always calls `debugfs_remove`, relying on C API tolerance for null/error values.

## `sources/bpf-next/rust/kernel/debugfs/file_ops.rs`
- Purpose: defines typed `bindings::file_operations` tables for text and binary DebugFS files, plus the glue callbacks that recover `T` from inode/file private data.
- Important symbols/config: `FileOps<T>` stores ops and mode; traits `ReadFile`, `ReadWriteFile`, `WriteFile`, `BinaryReadFile`, `BinaryWriteFile`, `BinaryReadWriteFile` expose static `FILE_OPS`; text reads use `seq_file` (`writer_open`, `writer_act`), text writes use `UserSlice`, binary paths use direct read/write callbacks with `file::Offset`.
- Dependencies: `Writer`, `Reader`, `BinaryWriter`, `BinaryReader`; `SeqFile`, `seq_print!`, `UserSlice`; `callback_adapters::Adapter` for layout adaptation.
- Integration role: ABI boundary between Rust data types and kernel VFS/debugfs callbacks; all `debugfs` constructors select one of these static vtables.
- Risks/study notes: soundness hinges on the invariant that inode/file private data really points to a live `T`; text write paths for read-write files assume `single_open` installed a `seq_file` in `file.private_data`; mode bits (`0o400/0o200/0o600`) are baked into each vtable.

## `sources/bpf-next/rust/kernel/debugfs/traits.rs`
- Purpose: trait surface for formatting and mutating DebugFS-exported values, with many blanket impls for common kernel container types.
- Important symbols/config: `Writer` defaults to `Debug` output with trailing newline; `Reader` parses UTF-8 text into `Mutex<T: FromStr>` or `Atomic<T>`; `BinaryWriter`, `BinaryReaderMut`, and `BinaryReader` handle file-offset-aware binary IO and delegate through `Mutex`, `Box`, `Pin<Box<_>>`, `Arc`, and `Vec`.
- Dependencies: `UserSliceReader`/`UserSliceWriter`, `fs::file::Offset`, `AsBytes`/`FromBytes`, `Mutex`, `Atomic`, `Arc`, allocator traits.
- Integration role: the trait contracts that drive all typed DebugFS file creation APIs and static file-op selection.
- Risks/study notes: text readers use fixed-size stack buffers (`128` bytes for `Mutex<T>`, `21` for atomics), so larger writes return `EINVAL`; default `Writer for T: Debug` is convenient but explicitly not stability-safe across Rust versions; binary `Vec<T>` impls rely on byte-layout traits rather than per-element serialization.

## `sources/bpf-next/rust/kernel/device.rs`
- Purpose: core Rust abstraction for `struct device`, including context-typed references (`Normal`, `Bound`, `Core`, `CoreInternal`), refcounting, logging, firmware-node access, and bound-driver private data handling.
- Important symbols/config: `Device<Ctx>` is `repr(transparent)` over `bindings::device`; `CoreInternal::set_drvdata` stores pinned `KBox<T>` as foreign data and writes a `TypeId` into `device_private.driver_type`; `Bound::drvdata` validates type identity before borrowing; macros `impl_device_context_deref!` and `impl_device_context_into_aref!` encode the context hierarchy.
- Dependencies: `ARef`, `ForeignOwnable`, `Opaque`, `TypeId`, many raw device-core bindings (`get_device`, `put_device`, `dev_set_drvdata`, `_dev_printk`, `__dev_fwnode`, `dev_name`).
- Integration role: shared device foundation used by bus abstractions, devres, DMA, DRM, property APIs, and driver registration code.
- Risks/study notes: `from_raw` is broadly unsafe and caller-chosen `Ctx` must match the actual lifetime guarantees of the scope; private-data typing depends on raw `TypeId` storage layout inside C memory and a static size assertion; `pr_dbg` is gated by `debug_assertions`, not dynamic debug.

## `sources/bpf-next/rust/kernel/device/property.rs`
- Purpose: Rust interface to firmware node (`fwnode_handle`) queries, including scalar properties, integer arrays, child traversal, and reference-argument lookup.
- Important symbols/config: `FwNode` is a refcounted wrapper with `AlwaysRefCounted`; `Property` and `PropertyInt` make `property_read` generic over `CString`, integers, and fixed-size arrays; `PropertyGuard` distinguishes required vs optional properties and logs missing required ones with `dev_err!`.
- Dependencies: firmware/property bindings (`fwnode_property_*`, child-node iteration helpers), `ARef`, `CString`, `KVec`, `Device`, `MaybeUninit`.
- Integration role: user-facing property layer returned from `Device::fwnode()`, intended for drivers and subsystems consuming OF/ACPI/unified property data.
- Risks/study notes: array reads assume C helpers fully initialize the requested output slice on success; `property_read_array_vec` trusts caller-provided `len`; `children()` carefully transfers refcounts with `ARef::into_raw` to match `fwnode_get_next_child_node` semantics.

## `sources/bpf-next/rust/kernel/device_id.rs`
- Purpose: generic infrastructure for zero-terminated bus/subsystem device-ID tables with optional per-entry context storage.
- Important symbols/config: unsafe `RawDeviceId` requires layout-compatibility with a raw C ID type; `RawDeviceIdIndex` adds a byte offset for writing an index/context field; `IdArray<T, U, N>` stores both raw IDs and parallel Rust metadata, with a zeroed sentinel via `RawIdArray`.
- Dependencies: only `MaybeUninit` and core memory primitives; consumers are bus-specific ID wrappers and `driver::Adapter` matching logic.
- Integration role: compile-time-safe builder for driver ID tables and modpost-visible exported aliases via `module_device_table!`.
- Risks/study notes: `IdArray::build` uses `transmute_copy`, raw byte offset writes, and `mem::forget(ids)`, so layout mistakes in `RawDeviceId`/`RawDeviceIdIndex` are catastrophic; `IdTable::as_ptr` returns a pointer with provenance covering the sentinel, which is why it casts from `self` rather than `ids.as_ptr()`.

## `sources/bpf-next/rust/kernel/devres.rs`
- Purpose: wraps kernel devres around a revocable Rust resource so device-bound resources are revoked on unbind and also cleaned up on normal Rust drop.
- Important symbols/config: `Devres<T>` holds `ARef<Device>` plus `Arc<Inner<T>>`; `Inner<T>` embeds `devres_node` and `Revocable<T>`; `new` pins and registers the node, taking an extra `Arc` ref for C-owned lifetime; drop path revokes data and tries to remove the node early.
- Dependencies: bound `Device`, `Revocable`, `Arc`, `ARef`, RCU guards, `ForeignOwnable`, raw devres bindings wrapped in `base` `#[inline(never)]` helpers.
- Integration role: subsystem building block for device-tied Rust resources; also provides `register_foreign`/`register` helpers for “run Drop on unbind” patterns without exposing full `Devres<T>`.
- Risks/study notes: correctness depends on exact ownership accounting between Rust `Arc` refs and the C devres list; `access(&Device<Bound>)` proves non-revocation by pointer equality on the same bound device; comments note monomorphization/export issues as the reason for the `base` wrapper layer.

## `sources/bpf-next/rust/kernel/dma.rs`
- Purpose: DMA abstraction layer covering device DMA capability setup, coherent allocations (`Coherent`, `CoherentBox`, `CoherentHandle`), DMA attributes/directions, DebugFS binary export, and field-level access macros.
- Important symbols/config: `dma::Device` trait extends bus devices in `Core` context with `dma_set_*` helpers; `DmaMask` gives compile-time or fallible bitmask construction; `Attrs` wraps DMA attribute flags; `Coherent<T>` owns mapped coherent memory and DMA address, `CoherentBox<T>` adds safe CPU-only mutable initialization before exposing DMA handle, `CoherentHandle` allocates with `DMA_ATTR_NO_KERNEL_MAPPING`.
- Dependencies: `device::{Bound, Core}`, raw DMA mapping bindings, `KnownSize`, `AsBytes`/`FromBytes`, `debugfs::BinaryWriter`, `UserSliceWriter`.
- Integration role: central Rust-side DMA memory API for drivers, with direct ties to `Device<Bound>` lifetime guarantees and optional DebugFS dumping via binary reads.
- Risks/study notes: comments explicitly flag an unresolved soundness/lifecycle issue that DMA allocations may outlive device resources because they are not yet embedded in `Devres`; safe `Deref/DerefMut` on `CoherentBox` are only sound before conversion to `Coherent`; `dma_read!`/`dma_write!` intentionally use volatile access as a kernel-style escape hatch for hardware races, not general Rust data-race safety.

## `sources/bpf-next/rust/kernel/driver.rs`
- Purpose: generic driver-registration and device/driver matching framework for bus abstractions.
- Important symbols/config: unsafe `DriverLayout` describes how a bus-specific driver struct embeds `struct device_driver`; unsafe `RegistrationOps` supplies subsystem-specific register/unregister calls; `Registration<T>` attaches a generic `post_unbind_rust` callback that drops stored driver private data after unbind; `Adapter` provides shared OF/ACPI ID-table matching logic.
- Dependencies: `device`, `acpi`, `of`, `Opaque`, `ThisModule`, raw driver-core bindings via `bindings::device_driver`.
- Integration role: reusable layer for building PCI/platform/auxiliary-style Rust bus frameworks and their `module_driver!` helpers.
- Risks/study notes: `callbacks_attach` mutates an embedded C subobject at a byte offset supplied by unsafe trait implementers, so offset mistakes corrupt driver state; the generic `post_unbind_callback` assumes `T::DriverData` matches what the bus stored in device drvdata.

## `sources/bpf-next/rust/kernel/drm/device.rs`
- Purpose: typed Rust wrapper for `struct drm_device` paired with a specific `drm::Driver` implementation and inline driver data.
- Important symbols/config: `Device<T>` stores `Opaque<drm_device>` plus `T::Data`; static `VTABLE` builds a `drm_driver` from driver metadata, GEM object ops, file callbacks, and ioctl tables; `new` allocates with `__drm_dev_alloc`, initializes `data`, then swaps in the final vtable with `release`.
- Dependencies: `device`, `drm::driver::AllocImpl`, `drm::File`, `ARef`, workqueue traits, `Kmalloc` layout helpers, raw DRM bindings.
- Integration role: core typed device object underpinning DRM driver registration, file opens, GEM allocation callbacks, and workqueue integration.
- Risks/study notes: init sequence deliberately uses a temporary vtable without `release` until `data` is initialized to avoid dropping uninitialized Rust fields on failure; `from_raw` is only sound when the C `drm_device` is embedded in the expected `Device<T>` type.

## `sources/bpf-next/rust/kernel/drm/driver.rs`
- Purpose: DRM-specific driver trait and userspace registration wrapper.
- Important symbols/config: `Driver` trait binds associated `Data`, GEM `Object`, `File`, metadata, and static ioctl table; `AllocOps` describes memory-manager callbacks used by `drm::device::Device`; `Registration<T>` calls `drm_dev_register` and unregisters on drop; `new_foreign_owned` ties registration lifetime to a bound generic `Device` through devres.
- Dependencies: `drm`, generic `device`, `devres`, `ARef`, DRM bindings.
- Integration role: bridge from typed Rust DRM devices to the DRM core’s registration lifecycle, including optional device-managed auto-unregister.
- Risks/study notes: `new_foreign_owned` checks that the DRM device’s underlying generic device matches the provided bound device by raw pointer equality; safe lifetime behavior relies on devres unregister ordering rather than local state in `Registration<T>`.

## `sources/bpf-next/rust/kernel/drm/file.rs`
- Purpose: typed wrapper for open DRM client files and the driver hooks that create/destroy driver-private file state.
- Important symbols/config: `DriverFile` trait defines `open(&drm::Device<_>) -> Pin<KBox<Self>>`; `File<T>` wraps `struct drm_file` and exposes `inner() -> Pin<&T>` by reading `driver_priv`; `open_callback` stores `KBox::into_raw` in `driver_priv`, `postclose_callback` reconstructs and drops it.
- Dependencies: `drm`, `Opaque`, raw DRM file bindings.
- Integration role: per-open client state layer used by ioctl dispatch and GEM open/close callbacks.
- Risks/study notes: soundness depends on only opening files through the matching `DriverFile` implementation and on `postclose_callback` being the unique place that reclaims `driver_priv`; `inner()` assumes `open_callback` already initialized `driver_priv`.

## `sources/bpf-next/rust/kernel/drm/gem/mod.rs`
- Purpose: base Rust GEM object infrastructure: generic object wrapper, refcounting macro, per-object driver hooks, handle lookup/creation, and default DRM file operations.
- Important symbols/config: `DriverObject` trait defines object creation plus optional per-file open/close hooks; `IntoGEMObject` abstracts conversion to/from raw `drm_gem_object`; `Object<T>` stores `Opaque<drm_gem_object>` plus pinned driver data and sets `OBJECT_FUNCS`; `BaseObject` adds handle/mmap helpers; `create_fops()` builds DRM GEM file operations.
- Dependencies: `drm`, `AllocImpl`, `AllocOps`, `ARef`, `Opaque`, raw GEM/DRM bindings.
- Integration role: shared GEM backbone for both simple Rust GEM objects and shmem-backed GEM helper objects.
- Risks/study notes: `Object::new` must call `drm_gem_private_object_fini` if `drm_gem_object_init` partially initialized then failed; `lookup_handle` assumes the file’s driver type and object type line up, enforced by trait associations rather than runtime checks.

## `sources/bpf-next/rust/kernel/drm/gem/shmem.rs`
- Purpose: GEM shmem-helper-backed object implementation with optional inherited DMA reservation object and write-combine mapping control.
- Important symbols/config: `ObjectConfig` carries `map_wc` and optional `parent_resv_obj`; `Object<T>` embeds `drm_gem_shmem_object`, optional parent `ARef`, and inner driver data; static `VTABLE` wires standard shmem helper callbacks.
- Dependencies: `drm::gem`, `driver::AllocImpl`, `device`, `ARef`, `Opaque`, shmem helper bindings.
- Integration role: specialized GEM object flavor for drivers using the kernel’s shmem GEM helpers instead of fully custom GEM memory management.
- Risks/study notes: comments note manual DMA reservation lock handling is still pending better Rust ww-mutex support; when `parent_resv_obj` is used, the new object reuses the parent reservation pointer before the object is exposed, so ordering there is important.

## `sources/bpf-next/rust/kernel/drm/ioctl.rs`
- Purpose: ioctl-number helpers and macro machinery for declaring typed DRM ioctl tables.
- Important symbols/config: `IO`, `IOR`, `IOW`, `IOWR` wrap generic ioctl encoders with `DRM_IOCTL_BASE`; flag constants expose DRM ioctl permission bits; `declare_drm_ioctls!` builds a static `drm_ioctl_desc` array and generates per-ioctl C callbacks.
- Dependencies: generic `ioctl` module, `uapi`, `bindings::drm_ioctl_desc`, `drm::Device`, `drm::File`.
- Integration role: compile-time-checked bridge from Rust ioctl handlers to DRM core dispatch, referenced by `drm::Driver::IOCTLS`.
- Risks/study notes: macro asserts command ordering and struct size equality with UAPI ioctl encoding, but explicitly notes there is no type-system enforcement that the runtime device/file belong to the same driver for a generated handler.

## `sources/bpf-next/rust/kernel/drm/mod.rs`
- Purpose: top-level DRM Rust module surface.
- Important symbols/config: re-exports `Device`, `Driver`, `DriverInfo`, `Registration`, and `File`; exposes submodules `device`, `driver`, `file`, `gem`, and `ioctl`; contains a crate-private `Sealed` trait namespace for internal trait sealing.
- Dependencies: purely organizational over the sibling DRM modules.
- Integration role: public entry point for DRM abstractions used by Rust DRM drivers and helper code.
- Risks/study notes: minimal logic here; the main study value is understanding how this module curates the public API and hides sealing/internal implementation details.
