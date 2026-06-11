## `sources/bpf-next/rust/kernel/error.rs`
- Purpose: central Rust wrapper for kernel `errno` handling, including a C-compatible `Error` newtype, `Result` alias, and helpers for C integer / error-pointer interop.
- Important symbols: `code` module of predefined `Error` constants via `declare_err!`; `Error::{from_errno,to_errno,to_ptr,name}`; `to_result`, `from_err_ptr`, `from_result`; `VTABLE_DEFAULT_ERROR`.
- Dependencies/integration: relies on generated `bindings` errno constants and helpers such as `ERR_PTR`, `IS_ERR`, `PTR_ERR`, `errname`; also converts common Rust allocation/format/UTF-8 errors into kernel errno values.
- Risks/study notes: many invariants hinge on “negative and within `MAX_ERRNO`”; out-of-range inputs degrade to `EINVAL` with warning; `from_err_ptr`/`from_result` are key ABI bridges when wrapping C APIs or implementing `extern "C"` callbacks.

## `sources/bpf-next/rust/kernel/faux.rs`
- Purpose: RAII wrapper for registering/unregistering kernel faux-bus devices.
- Important symbols: `Registration(NonNull<faux_device>)`, `Registration::new`, `AsRef<device::Device>`, `Drop`.
- Dependencies/integration: thin layer over `bindings::faux_device_create/destroy`; integrates with the generic `device::Device` abstraction so faux devices can be treated as normal devices.
- Risks/study notes: construction assumes C API returns either valid pointer or `NULL`; thread-safety is asserted manually with `unsafe impl Send/Sync`, so the correctness depends on device-core guarantees and single-destroy ownership.

## `sources/bpf-next/rust/kernel/firmware.rs`
- Purpose: safe ownership wrapper for `struct firmware` plus compile-time `.modinfo` firmware entry generation.
- Important symbols: `Firmware::{request,request_nowarn,size,data}`, private `FwFunc`; `module_firmware!` macro; `ModInfoBuilder<N>` const builder.
- Dependencies/integration: wraps `request_firmware`-family C APIs and `release_firmware`; the macro feeds module metadata into the linker `.modinfo` section.
- Risks/study notes: `request_internal` trusts nonzero return semantics and then assumes `fw` is initialized; `ModInfoBuilder` enforces a strict build-length contract and uses `build_error!` for const-time misuse like calling `push` before `new_entry`.

## `sources/bpf-next/rust/kernel/fmt.rs`
- Purpose: kernel-facing formatting shim that extends formatting support to foreign types without requiring direct `core::fmt::Display` impls.
- Important symbols: reexports of `core::fmt`; `Adapter<T>`; custom `fmt::Display` trait; forwarding macros `impl_fmt_adapter_forward!` and `impl_display_forward!`.
- Dependencies/integration: used with the kernel `fmt!` macro/prelude so Rust kernel code can format types that only implement the custom trait.
- Risks/study notes: this deliberately splits from standard `Display`; when reading call sites, distinguish `kernel::fmt::Display` implementations from ordinary `core::fmt::Display`.

## `sources/bpf-next/rust/kernel/fs.rs`
- Purpose: small namespace module for filesystem abstractions.
- Important symbols: submodules `file` and `kiocb`; reexports `File`, `LocalFile`, `Kiocb`.
- Dependencies/integration: acts as the public entry point for file-descriptor/file-position and async I/O callback wrappers.
- Risks/study notes: no logic here; the real behavior lives in the submodules.

## `sources/bpf-next/rust/kernel/fs/file.rs`
- Purpose: Rust wrappers for kernel `struct file`, fd lookup/installation, file flags, and thread-safety distinctions around `fdget_pos`.
- Important symbols: `File` vs `LocalFile`; `flags` module; `LocalFile::fget`, `assume_no_fdget_pos`, `cred`, `flags`; `FileDescriptorReservation`; `BadFdError`.
- Dependencies/integration: wraps `fget/get_file/fput`, fd reservation APIs, and `struct file` fields; integrates with `ARef`/`AlwaysRefCounted` and `Credential`.
- Risks/study notes: the key invariant is whether any active `fdget_pos` bypassed `f_pos_lock`; `LocalFile -> File` conversion is `unsafe` because violating it can create file-position races; fd reservations are intentionally `!Send` via `NotThreadSafe` so `current` does not change between reserve/install.

## `sources/bpf-next/rust/kernel/fs/kiocb.rs`
- Purpose: minimal typed wrapper for `struct kiocb`, mainly exposing file private data and `ki_pos`.
- Important symbols: `Kiocb<'a, T>`, `from_raw`, `file`, `ki_pos`, `ki_pos_mut`.
- Dependencies/integration: depends on `bindings::kiocb` layout and `ForeignOwnable` to interpret `private_data` as driver/filesystem-owned Rust data.
- Risks/study notes: very layout-sensitive; safety of `file()` depends on the file’s `private_data` actually being owned as `T`, so this is primarily infrastructure for typed file ops.

## `sources/bpf-next/rust/kernel/generated_arch_reachable_asm.rs.S`
- Purpose: generated assembly stub that expands `ARCH_WARN_REACHABLE` into a Rust-consumable literal stream.
- Important symbols: include of `<linux/bug.h>` and `::kernel::concat_literals!(ARCH_WARN_REACHABLE)`.
- Dependencies/integration: build-time bridge between C preprocessor/kernel arch macros and Rust-generated assembly sources.
- Risks/study notes: behavior is entirely arch/config driven by included headers; this file is meaningful as a codegen hook, not standalone logic.

## `sources/bpf-next/rust/kernel/generated_arch_static_branch_asm.rs.S`
- Purpose: generated assembly stub for arch-specific static-branch inline asm text.
- Important symbols: include of `<linux/jump_label.h>` and `concat_literals!(ARCH_STATIC_BRANCH_ASM(...))`.
- Dependencies/integration: supports Rust-side static branch machinery by importing exact asm syntax from kernel C headers.
- Risks/study notes: correctness depends on macro expansion matching the target arch ABI and relocation syntax.

## `sources/bpf-next/rust/kernel/generated_arch_warn_asm.rs.S`
- Purpose: generated assembly stub for arch-specific warning-site asm text.
- Important symbols: include of `<linux/bug.h>` and `concat_literals!(ARCH_WARN_ASM(...))`.
- Dependencies/integration: same C-preprocessor-to-Rust assembly bridge pattern as the other generated `.S` files.
- Risks/study notes: effectively metadata/codegen plumbing; any mismatch would surface as assembler/linker issues rather than Rust type errors.

## `sources/bpf-next/rust/kernel/gpu.rs`
- Purpose: top-level GPU subsystem module gate.
- Important symbols: conditional `pub mod buddy` behind `CONFIG_GPU_BUDDY = "y"`.
- Dependencies/integration: exposes GPU buddy allocator bindings only when the kernel config enables them.
- Risks/study notes: callers must account for config gating; absence of the module is a compile-time feature/config effect.

## `sources/bpf-next/rust/kernel/gpu/buddy.rs`
- Purpose: safe-ish Rust façade over the kernel GPU buddy allocator, including allocator creation, synchronized allocation/free, and typed block iteration.
- Important symbols: `GpuBuddyAllocMode`, `GpuBuddyAllocFlags`/`GpuBuddyAllocFlag` via `impl_flags!`; `GpuBuddyParams`; `GpuBuddy`, `AllocatedBlocks`, `AllocatedBlock`; pinned `GpuBuddyInner`.
- Dependencies/integration: wraps `gpu_buddy_init/alloc_blocks/free_list/fini`; uses `Arc`, pinned init, `Mutex`, and C intrusive lists via `interop::list::CListHead`/`clist_create!`.
- Risks/study notes: synchronization is manual and essential because frees happen in `Drop`; range-mode rejects empty ranges; lifetime of iterated blocks is tied to `AllocatedBlocks`; base offset is applied only in the Rust view, while raw C offsets remain allocator-relative.

## `sources/bpf-next/rust/kernel/i2c.rs`
- Purpose: full Rust I2C subsystem layer covering device IDs, driver registration, adapters/clients, and manual client creation.
- Important symbols: `DeviceId`, `IdTable`, `i2c_device_table!`; `Adapter<T>` implementing driver registration ops; `Driver` trait; `I2cAdapter`, `I2cBoardInfo`, `I2cClient`, `Registration`, `module_i2c_driver!`.
- Dependencies/integration: integrates with generic driver/device/of/acpi/devres infrastructure and raw I2C C APIs such as `i2c_register_driver`, `i2c_match_id`, `i2c_get_adapter`, `i2c_new_client_device`.
- Risks/study notes: driver registration requires at least one ID table at build time; probe/remove/shutdown rely on `drvdata` conventions and typed pin-init ownership; `TryFrom<&Device> for &I2cClient` depends on runtime type verification; manual client registration uses `from_err_ptr` and returns `ENODEV` on null.

## `sources/bpf-next/rust/kernel/id_pool.rs`
- Purpose: dynamic ID allocator backed by `BitmapVec`, with explicit grow/shrink request phases to support lock-dropping around allocation.
- Important symbols: `IdPool`, `ReallocRequest`, `PoolResizer`, `UnusedId`; methods `find_unused_id`, `grow_request/grow`, `shrink_request/shrink`, `release_id`.
- Dependencies/integration: built directly on `bitmap::BitmapVec` and allocation flags; intended for callers that need precise reallocation timing under locks.
- Risks/study notes: grow/shrink are deliberately revalidated because the bitmap may change while locks are dropped; `UnusedId` is a reservation object and only marks the bit on `acquire`; capacity never shrinks below `BitmapVec::MAX_INLINE_LEN`.

## `sources/bpf-next/rust/kernel/impl_flags.rs`
- Purpose: macro generator for strongly typed bitflag mask structs plus single-flag enums.
- Important symbols: `impl_flags!` expands a transparent mask type, a repr-backed enum, conversion impls, bitwise operators, and helpers like `empty`, `all_bits`, `contains`, `contains_any`, `contains_all`.
- Dependencies/integration: reused by modules such as the GPU buddy allocator to avoid handwritten flag boilerplate.
- Risks/study notes: `Not` and `BitXor` are masked with `all_bits()` so only declared flags survive; it assumes the provided enum values form the complete valid bit universe.

## `sources/bpf-next/rust/kernel/init.rs`
- Purpose: kernel extensions around `pin-init`, especially trait-based in-place initialization for smart pointers and convenience macros with `Error` defaults.
- Important symbols: `InPlaceInit<T>` with `try_pin_init/pin_init/try_init/init`; macros `try_init!` and `try_pin_init!`.
- Dependencies/integration: bridges `pin_init` with kernel allocation/error conventions (`AllocError`, `Flags`, `Error`), and is foundational for many pinned kernel abstractions.
- Risks/study notes: safety remains in the initializer bodies; the wrappers only adapt error types and allocation style, so partial-init cleanup rules from `pin-init` still matter.

## `sources/bpf-next/rust/kernel/interop.rs`
- Purpose: namespace for low-level Rust/C interop helpers not meant for ordinary driver consumption.
- Important symbols: currently only `pub mod list`.
- Dependencies/integration: acts as a boundary layer for FFI-oriented infrastructure.
- Risks/study notes: intentionally small; consumers should prefer higher-level Rust-native APIs unless they truly share C-managed data structures.

## `sources/bpf-next/rust/kernel/interop/list.rs`
- Purpose: typed read-side wrappers for C `list_head` intrusive circular lists, including pinned sentinel initialization and typed iteration.
- Important symbols: `CListHead`, `CList<T, OFFSET>`, `CListIter`, `clist_create!`.
- Dependencies/integration: depends on raw `bindings::list_head`, `INIT_LIST_HEAD`, and offset-based reinterpretation of C structs via transparent Rust wrappers.
- Risks/study notes: no concurrent mutation is allowed during borrowed iteration; correctness depends on the supplied `OFFSET` and wrapper layout; `is_linked` treats a self-pointing sentinel as empty.

## `sources/bpf-next/rust/kernel/io.rs`
- Purpose: generic I/O abstraction layer for MMIO-like backends, with runtime-checked and compile-time-checked access patterns plus typed register locations.
- Important symbols: `MmioRaw`, `Mmio`, `RelaxedMmio`; `IoCapable<T>`, `IoLoc<T>`, `Io`, `IoKnownSize`; `PhysAddr`, `ResourceSize`.
- Dependencies/integration: wraps kernel MMIO read/write bindings and reexports the register/resource submodules; typed register support is delegated to `io::register`.
- Risks/study notes: `MmioRaw` alone proves nothing about mapping validity; infallible methods require compile-time `SIZE` via `IoKnownSize`; address validation enforces both bounds and alignment through `offset_valid`.

## `sources/bpf-next/rust/kernel/io/mem.rs`
- Purpose: device-resource-managed MMIO mapping helpers, including optional exclusive region reservation.
- Important symbols: `IoRequest`, `IoMem<SIZE>`, `ExclusiveIoMem<SIZE>`, `iomap[_sized]`, `iomap_exclusive[_sized]`.
- Dependencies/integration: uses `Resource` metadata, `Devres`, `ioremap/ioremap_np/iounmap`, and region reservation via `io::resource`.
- Risks/study notes: exclusive mapping first reserves the region and fails with `EBUSY`; `IoMem::ioremap` rejects zero-sized resources and chooses `ioremap_np` if the resource has `IORESOURCE_MEM_NONPOSTED`; runtime-vs-compile-time bounds behavior follows whether `SIZE` is known.

## `sources/bpf-next/rust/kernel/io/poll.rs`
- Purpose: polling helpers for repeatedly reading hardware state until ready, error, or timeout/retry exhaustion.
- Important symbols: `read_poll_timeout`, `read_poll_timeout_atomic`.
- Dependencies/integration: uses `Delta`, `Instant<Monotonic>`, `fsleep`/`udelay`, `cpu_relax`, and `might_sleep`.
- Risks/study notes: nonatomic version always calls `might_sleep`; both helpers return the last successful value only when `cond` matches, otherwise `ETIMEDOUT`; callers supply the actual I/O closure, so error propagation is direct and unmodified.

## `sources/bpf-next/rust/kernel/io/register.rs`
- Purpose: large macro-and-traits framework for defining typed hardware registers, bitfields, fixed/relative locations, and register arrays.
- Important symbols: traits `Register`, `FixedRegister`, `WithBase`, `RegisterBase`, `RegisterArray`, `RelativeRegisterArray`, `LocatedRegister`; location types `FixedRegisterLoc`, `RelativeRegisterLoc`, `RegisterArrayLoc`, `RelativeRegisterArrayLoc`; macro `register!`.
- Dependencies/integration: built on `IoLoc`, `Bounded`/`TryIntoBounded`, compile-time assertions, and `kernel::fmt::Debug`; designed to plug directly into `Io::read/write/update`.
- Risks/study notes: macro expansion is dense but disciplined: aliases reuse offsets, arrays enforce bounds, relative registers require base-family marker types, and field setters/getters encode bit widths in types; this is a key ABI-facing DSL because it fixes register layout and access semantics at compile time.

## `sources/bpf-next/rust/kernel/io/resource.rs`
- Purpose: wrappers for kernel resource trees and exclusive subregion requests.
- Important symbols: `Resource`, `Region`, `Flags`; methods `request_region`, `size`, `start`, `name`, `flags`.
- Dependencies/integration: wraps `struct resource`, `__request_region`, `release_region`, `release_mem_region`, and is used by MMIO mapping helpers.
- Risks/study notes: `Region` stores the `CString` name to preserve ownership while the kernel holds the pointer; release path chooses mem-vs-io release based on flags, so flag correctness matters.

## `sources/bpf-next/rust/kernel/ioctl.rs`
- Purpose: Rust equivalents of standard `_IOC` ioctl number construction/decomposition macros.
- Important symbols: `_IOC`, `_IO`, `_IOR<T>`, `_IOW<T>`, `_IOWR<T>`, `_IOC_DIR`, `_IOC_TYPE`, `_IOC_NR`, `_IOC_SIZE`.
- Dependencies/integration: depends on `uapi::_IOC_*` masks/shifts and `build_assert!` for const-time range validation.
- Risks/study notes: ABI-critical because ioctl numbers encode direction/type/number/size; generic `_IOR/_IOW/_IOWR` tie encoded size directly to `size_of::<T>()`.

## `sources/bpf-next/rust/kernel/iommu/mod.rs`
- Purpose: top-level IOMMU support namespace.
- Important symbols: `pub mod pgtable`.
- Dependencies/integration: just exposes page-table functionality.
- Risks/study notes: no logic here; real contracts are in `pgtable.rs`.

## `sources/bpf-next/rust/kernel/iommu/pgtable.rs`
- Purpose: Rust wrapper around `io_pgtable` allocation and page map/unmap operations for IOMMU page tables.
- Important symbols: `prot` flags module; `Config`; `IoPageTable<F>`; `IoPageTableFmt`; concrete format `ARM64LPAES1`; methods `new/new_raw`, `map_pages`, `unmap_pages`, `raw_*`, `ttbr`, `mair`.
- Dependencies/integration: wraps `alloc_io_pgtable_ops/free_io_pgtable_ops` and ops-table callbacks; integrates with `Devres`, device binding, kernel alloc flags, and `PhysAddr`.
- Risks/study notes: mapping/unmapping safety is externalized to the caller because overlap/liveness/TLB discipline cannot be proven in Rust here; the provided flush ops are explicit no-ops, so users must understand that TLB invalidation is delegated elsewhere.

## `sources/bpf-next/rust/kernel/iov.rs`
- Purpose: typed wrappers for `struct iov_iter` as source or destination streams, supporting copy helpers and simple buffered read semantics.
- Important symbols: `IovIterSource<'data>`, `IovIterDest<'data>`; `from_raw`, `len`, `advance`, `revert`, `copy_from_iter[_vec/_raw]`, `copy_to_iter`, `simple_read_from_buffer`.
- Dependencies/integration: uses raw `iov_iter` layout and C helpers like `_copy_from_iter`, `_copy_to_iter`, `iov_iter_advance/revert`; integrates with kernel allocators for vector growth.
- Risks/study notes: direction is runtime-asserted against `data_source`; both types are intentionally non-`Send` by lifetime/PhantomData modeling; `copy_from_iter_raw` relies on the C API guarantee that it never writes uninitialized bytes.

## `sources/bpf-next/rust/kernel/irq.rs`
- Purpose: public IRQ abstraction entry point.
- Important symbols: submodules `flags` and `request`; reexports `Flags`, `Registration`, `ThreadedRegistration`, handler traits and return enums.
- Dependencies/integration: packages interrupt flag definitions with request/registration machinery from the unseen `request` module.
- Risks/study notes: only partial surface is visible here; actual request/handler semantics are outside this prompt.

## `sources/bpf-next/rust/kernel/irq/flags.rs`
- Purpose: typed wrapper for IRQ request flags used during handler registration.
- Important symbols: `Flags(c_ulong)` constants such as `TRIGGER_*`, `SHARED`, `ONESHOT`, `NO_SUSPEND`, `NO_THREAD`, `NO_AUTOEN`; bitwise ops and `into_inner`.
- Dependencies/integration: direct mapping to `IRQF_*` C constants from `bindings`, intended for the IRQ registration APIs reexported by `irq.rs`.
- Risks/study notes: combinations are validated by lower layers, not by this type; shared IRQ users must coordinate on sharing/trigger semantics, so type safety here is mostly representational rather than policy-enforcing.
