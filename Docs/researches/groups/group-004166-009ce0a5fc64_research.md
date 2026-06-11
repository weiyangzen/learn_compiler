## `sources/bpf-next/rust/kernel/num/bounded.rs`
- Purpose: defines `Bounded<T, const N: u32>`, a `#[repr(transparent)]` integer wrapper that statically or dynamically enforces “value fits in N bits”, mainly for bitfields and narrow integer domains.
- Important symbols: `fits_within!`/`fits_within`, `impl_const_new!` for compile-time constructors, unsafe `__new` invariant gate, runtime `try_new`, optimization-based `from_expr`, shape-changing ops `extend`/`try_shrink`/`cast`/`shr`/`shl`, and `TryIntoBounded`.
- Dependencies/integration: relies on `kernel::num::Integer`, kernel assertion macros (`const_assert!`, `build_assert!`), `Zeroable`, and extensive trait impls so `Bounded` interoperates with primitive ints, formatting, arithmetic, and comparisons without exposing unchecked construction.
- Risks: soundness depends on all instances flowing through `__new`; `cast` and primitive conversions use `unwrap_unchecked()` under trait-bound proofs, so any mismatch in `Integer` semantics or size-rule traits would become UB. `from_expr` also explicitly depends on compiler optimization/proof strength, so it is intentionally less robust than `new`.
- Study notes: the `AtLeastXBits`/`FitsInXBits` marker-trait ladders are a workaround for missing `generic_const_exprs`; they encode infallible conversion rules at the type level. `Deref` rechecks invariants and uses `unreachable_unchecked()` to help optimization.

## `sources/bpf-next/rust/kernel/of.rs`
- Purpose: small Open Firmware / Device Tree adapter layer for matching devices from Rust platform drivers.
- Important symbols: `DeviceId(bindings::of_device_id)`, `IdTable<T>`, `DeviceId::new(&'static CStr)`, and `of_device_table!` which builds an `IdArray` plus `module_device_table!` aliasing for `modpost`.
- Dependencies/integration: integrates with generic `device_id::{RawDeviceId, RawDeviceIdIndex}` infrastructure; `index()` reads the `data` field so match tables can map kernel IDs back to Rust-side per-entry info.
- Risks: `DeviceId::new` manually zero-initializes and byte-copies the compatible string in const context; correctness depends on the provided `CStr` including NUL and fitting inside the underlying `compatible` buffer.
- Study notes: this file is intentionally minimal; most matching behavior is delegated to the shared device-id framework and platform-bus driver adapter logic elsewhere.

## `sources/bpf-next/rust/kernel/opp.rs`
- Purpose: Rust wrapper over Linux OPP (Operating Performance Points) APIs for device power/performance tables, dynamic OPP creation, search, configuration, and optional cpufreq integration.
- Important symbols: unit wrappers `MicroVolt`/`MicroWatt`, dynamic OPP `Data` and RAII `Token`, `SearchType`, `ConfigOps` vtable trait, `Config<T>` builder returning `ConfigToken`, refcounted `Table`, refcounted `OPP`, and `FreqTable` behind `CONFIG_CPU_FREQ`.
- Dependencies/integration: heavily FFI-driven through `bindings::dev_pm_opp_*`; integrates with `Device`, `ARef`, `Cpumask/CpumaskVar`, `cpufreq`, `CString`, `Opaque`, and kernel error helpers like `to_result`, `from_err_ptr`, `from_result`.
- Risks: lifetime and ownership are subtle. `Table` must balance table refs, OF table registration, cpumask-based registration, and optional energy-model registration in `Drop`; misuse of C-side ownership assumptions would leak or double-release. Callback bridges in `Config<T>` assume C passes valid pointers and that Rust closures do not capture ownership incorrectly.
- Study notes: `set_config` deliberately constrains the closure to `Fn` to prevent accidental moves of temporary C-string arrays. Search APIs encode exact/ceil/floor behavior distinctly, and some modes require extra inputs (`available` for exact frequency search, no exact mode for bandwidth search).

## `sources/bpf-next/rust/kernel/page.rs`
- Purpose: safe-ish ownership wrapper for single-page allocation plus borrowed-page views for vmalloc-backed pages, with helper APIs for mapping and bounded raw access.
- Important symbols: `PAGE_SHIFT`, `PAGE_SIZE`, `PAGE_MASK`, `page_align`, owning `Page`, non-owning `BorrowedPage<'a>`, trait `AsPageIter`, and raw I/O helpers `read_raw`, `write_raw`, `fill_zero_raw`, `copy_from_user_slice_raw`.
- Dependencies/integration: wraps `alloc_pages`/`__free_pages`, `kmap_local_page`/`kunmap_local`, page metadata helpers, and `UserSliceReader`. The closure-based mapping helpers centralize local-map lifetime handling.
- Risks: all read/write/zero/user-copy methods are `unsafe` because callers must prevent races on the underlying page. Bounds are checked, but aliasing and thread-local mapping rules still matter. `BorrowedPage` uses `ManuallyDrop<Page>` specifically to avoid freeing a page it does not own.
- Study notes: `with_pointer_into_page` is the key guardrail; it validates `offset + len <= PAGE_SIZE` before mapping. `BorrowedPage` is meant for page-like memory owned elsewhere, such as `VBox`/vmalloc iterators.

## `sources/bpf-next/rust/kernel/pci.rs`
- Purpose: primary Rust PCI bus abstraction layer covering driver registration, device IDs, typed `pci_dev` access, and re-exports for BAR/config/IRQ helpers.
- Important symbols: `Adapter<T: Driver>` implementing generic driver-registration traits, `module_pci_driver!`, `DeviceId` constructors (`from_id`, `from_class`, `from_class_and_vendor`), `Driver` trait, `Device<Ctx>`, and re-exported `Bar`, `ConfigSpace`, `IrqVector`, `Vendor`, `Class`, etc.
- Dependencies/integration: plugs into generic kernel Rust driver framework (`driver`, `device`, `device_id`, `ThisModule`), stores Rust driver state via `set_drvdata`, and bridges probe/remove callbacks from the PCI core.
- Risks: probe/remove soundness depends on the invariant that `remove_callback` only runs after successful probe storing `Pin<KBox<T>>`. Raw conversions between `device::Device` and `pci::Device` rely on bus-type checks and `container_of!`.
- Study notes: `DeviceId`’s `RawDeviceIdIndex` implementation uses `driver_data` as the Rust table-info index, mirroring the shared id-table pattern used across buses. `Device<Core>` exposes enable/bus-master helpers; `Device<Bound>` gets richer I/O/IRQ helpers in submodules.

## `sources/bpf-next/rust/kernel/pci/id.rs`
- Purpose: typed PCI class-code and vendor-ID catalog with formatting and mask helpers.
- Important symbols: `Class(u32)`, `ClassMask::{Full, ClassSubclass}`, `Vendor(u16)`, `Class::to_24bit_class`, `TryFrom<u32> for ClassMask`, and the large macro-generated constant sets plus `Display` implementations.
- Dependencies/integration: values come from `bindings::PCI_CLASS_*` and `bindings::PCI_VENDOR_ID_*`; consumed by `pci::DeviceId` constructors and device inspection methods.
- Risks: class normalization is intentionally asymmetric: 16-bit class constants are shifted into 24-bit storage, while already-24-bit values are left as-is. Matching code must respect that convention or it will miscompare.
- Study notes: known class/vendor constants print symbolic names through `Display`; unknown values fall back to hex via `Debug`, which is useful for diagnostics without losing raw identity.

## `sources/bpf-next/rust/kernel/pci/io.rs`
- Purpose: PCI MMIO and configuration-space access layer.
- Important symbols: `ConfigSpaceSize`, marker types `Normal`/`Extended`, trait `ConfigSpaceKind`, `ConfigSpace<'a, S>`, macro-generated `IoCapable` impls for config reads/writes, `Bar<const SIZE: usize>`, and `Device<Bound>` helpers `iomap_region*`, `cfg_size`, `config_space*`.
- Dependencies/integration: ties `pci_dev` resources to generic `io::{Io, IoCapable, IoKnownSize, Mmio, MmioRaw}` and `Devres`, so BAR mappings can be managed automatically on device teardown.
- Risks: `Bar::new` must successfully pair `pci_request_region` with `pci_release_region` and `pci_iomap` with `pci_iounmap` across all error paths; the code handles this explicitly. Config-space accessors ignore C return codes, so they are intentionally infallible wrappers around kernel helpers.
- Study notes: the const generic `SIZE` allows compile-time bounds checking for MMIO offsets. `config_space_extended` validates that the device actually exposes 4096-byte config space before constructing the typed accessor.

## `sources/bpf-next/rust/kernel/pci/irq.rs`
- Purpose: PCI IRQ vector allocation and request-registration helpers with devres-backed cleanup.
- Important symbols: `IrqType`, `IrqTypes`, `IrqVector<'a>`, `TryInto<IrqRequest<'a>> for IrqVector`, internal `IrqVectorRegistration`, and `Device<Bound>` methods `alloc_irq_vectors`, `request_irq`, `request_threaded_irq`.
- Dependencies/integration: wraps `pci_alloc_irq_vectors`, `pci_irq_vector`, `pci_free_irq_vectors`, and generic kernel IRQ registration types. Cleanup is tied to device lifetime through `devres::register`.
- Risks: `IrqVector<'a>` validity depends on the associated vector allocation staying alive; the design ties vectors to `&Device<Bound>` and a devres registration to reduce misuse, but callers still need to keep allocation/usage ordering sane.
- Study notes: `IrqTypes::with` is a simple flag builder. The API returns a `RangeInclusive<IrqVector>` because successful allocation yields a contiguous 0-based vector index range.

## `sources/bpf-next/rust/kernel/pid_namespace.rs`
- Purpose: thin refcounted wrapper around `struct pid_namespace`.
- Important symbols: `PidNamespace`, `as_ptr`, `from_ptr`, and `AlwaysRefCounted` impl using `get_pid_ns`/`put_pid_ns`.
- Dependencies/integration: uses `Opaque<bindings::pid_namespace>` and the shared `ARef`/`AlwaysRefCounted` ownership model used elsewhere in the Rust kernel bindings.
- Risks: `from_ptr` is fully unsafe and trusts the caller for lifetime validity. The wrapper exposes no higher-level namespace operations here, so correctness is almost entirely about pointer/refcount discipline.
- Study notes: this file is intentionally infrastructure-only: it establishes safe refcount semantics first, leaving policy or richer namespace APIs to other modules.

## `sources/bpf-next/rust/kernel/platform.rs`
- Purpose: Rust platform-bus abstraction covering driver registration, OF/ACPI matching, resource lookup, and IRQ helpers.
- Important symbols: `Adapter<T: Driver>`, `module_platform_driver!`, `Driver` trait with optional `OF_ID_TABLE`/`ACPI_ID_TABLE`, `Device<Ctx>`, memory resource lookup (`resource_by_index/name`, `io_request_by_index/name`), IRQ request/accessor macros, and `TryFrom<&device::Device>` bus downcast.
- Dependencies/integration: sits on top of generic `driver` and `device` infrastructure, plus `of`, `acpi`, `io::Resource/IoRequest`, and generic IRQ registration APIs. Probe path uses shared adapter logic to recover per-ID info from OF/ACPI tables.
- Risks: as with PCI, remove assumes a successful prior probe stored pinned driver data. IRQ and resource lookups depend on C helpers and return kernel errno on failure; “optional” IRQ variants only suppress platform-core logging, not Rust-side errors.
- Study notes: the macro-generated IRQ registration methods are a convenience layer over `IrqRequest` plus `irq::Registration`/`ThreadedRegistration`. `Device<Bound>` is where resource acquisition APIs live, reflecting that binding/probing has completed.

## `sources/bpf-next/rust/kernel/prelude.rs`
- Purpose: convenience re-export module for common Rust-for-Linux items.
- Important symbols: core size/alignment and `Pin`, FFI integer/C-string types, proc macros (`module`, `vtable`, `fmt`, etc.), pin-init traits/types, allocator/container types, assertion/logging macros, error/result aliases, `UserPtr`, and `ThisModule`.
- Dependencies/integration: this is a dependency concentrator; other modules can `use kernel::prelude::*` and avoid repetitive imports.
- Risks: broad preludes improve ergonomics but can obscure where items originate and can increase accidental namespace collisions; several files in this subset depend on it heavily.
- Study notes: `#[doc(no_inline)]` is used so rustdoc points back to real source modules rather than flattening everything into the prelude page.

## `sources/bpf-next/rust/kernel/print.rs`
- Purpose: printk bridge and logging macro implementation for Rust code, plus a lightweight “once” primitive for print-once behavior.
- Important symbols: exported C callback `rust_fmt_argument` for `%pA`, `format_strings` compile-time generator for fixed `_printk` format strings, hidden `call_printk`/`call_printk_cont`, macros `print_macro!`, `pr_*`, `pr_cont!`, `OnceLite`, `do_once_lite!`, and `pr_*_once!`.
- Dependencies/integration: depends on kernel `_printk`, `RawFormatter`, Rust formatting machinery, and a custom `Atomic<State>` with relaxed ordering. Logging macros also depend on `crate::__LOG_PREFIX` supplied by module definitions.
- Risks: soundness around `rust_fmt_argument` and `call_printk` is FFI-sensitive; they assume fixed format strings and valid module-name pointers. `OnceLite` explicitly provides only execution uniqueness, not completion visibility/synchronization beyond relaxed atomic state updates.
- Study notes: the compile-time fixed-format-string generation avoids stack-built strings and enforces the exact `%s: %pA` / `%pA` layouts expected by the C side. `pr_debug!` is gated by `cfg!(debug_assertions)` rather than dynamic debug.

## `sources/bpf-next/rust/kernel/processor.rs`
- Purpose: exposes `cpu_relax()` as a Rust wrapper for the kernel processor primitive used in spin-wait paths.
- Important symbols: single `cpu_relax()` function.
- Dependencies/integration: delegates directly to `bindings::cpu_relax()`, described as both a power/yield hint and compiler barrier.
- Risks: minimal wrapper, but the visible snippet does not show an import for `bindings`; worth verifying surrounding module resolution if studying compileability from this file alone.
- Study notes: this is intentionally tiny infrastructure for low-level loops; semantics come entirely from the architecture/kernel implementation behind the binding.

## `sources/bpf-next/rust/kernel/ptr.rs`
- Purpose: pointer/alignment utility layer with const-friendly alignment validation and generic size/alignment helpers.
- Important symbols: `Alignment(NonZero<usize>)`, `Alignment::new/new_checked/of/as_usize/as_nonzero/log2/mask`, trait `Alignable` with impls for unsigned ints, trait `KnownSize` for sized and slice DSTs, and `const_align_up`.
- Dependencies/integration: relies on kernel `const_assert!` and re-exports projection machinery from `ptr::projection`; intended as low-level support for allocation, pointer math, and safe-ish raw-pointer abstractions.
- Risks: `Alignment::as_nonzero` uses `unreachable_unchecked()` to preserve the power-of-two invariant for optimization; invariant violations would be UB. `Alignable` on smaller integer types intentionally collapses too-large alignments to `0` on align-down.
- Study notes: this is a local replacement for unstable std alignment APIs. `KnownSize` generalizes `size_of` to DSTs using pointer metadata, which is important for projection code.

## `sources/bpf-next/rust/kernel/ptr/projection.rs`
- Purpose: macro and trait infrastructure for safe raw-pointer projection through fields and indexes without requiring the base pointer to refer to normal allocated memory.
- Important symbols: `OutOfBound`, unsafe traits `ProjectIndex<T>` and `ProjectField<const DEREF: bool>`, projection impls for slices/ranges, and the `project_pointer!` / `ptr::project!` macro.
- Dependencies/integration: builds on `KnownSize`, `build_error!`, `MaybeUninit`, and raw-pointer arithmetic. It is designed for use cases like MMIO or other nonstandard address spaces where ordinary references are not valid.
- Risks: this is subtle unsafe infrastructure. Soundness depends on trait impls preserving provenance and bounds, and on the `ProjectField<true>` ambiguity trick correctly blocking projection through custom `Deref` types. Field projection also intentionally checks for unaligned field access by type-checking `&(*ptr).field`.
- Study notes: the macro distinguishes compile-time checked indexing (`[idx]`) from fallible runtime checked indexing (`[idx]?`). The temporary `MaybeUninit` allocation is only for offset computation and should optimize away.

## `sources/bpf-next/rust/kernel/pwm.rs`
- Purpose: Rust abstraction for the PWM subsystem, covering consumer-side waveform operations and provider-side PWM chip/ops registration.
- Important symbols: `Waveform`, `RoundingOutcome`, consumer `Device`, `RoundedWaveform<WfHw>`, provider trait `PwmOps`, `Adapter<T>` bridging Rust trait methods to C `pwm_ops`, `PwmOpsVTable`, `Chip<T>`, `UnregisteredChip`, `Registration`, and `module_pwm_platform_driver!`.
- Dependencies/integration: uses `bindings::pwm_*`, generic `device`/`devres`, `ARef` refcounting, `Opaque`, and `platform`-driver registration indirectly through the convenience module macro. `Chip::new` allocates a C `pwm_chip` plus Rust private data and wires a custom release callback.
- Risks: this file is FFI- and lifetime-heavy. Correctness depends on the private-data layout promised by `pwmchip_alloc`, the custom release path dropping Rust `T` exactly once, and serialization/deserialization of `T::WfHw` fitting within `PWM_WFHWSIZE`. Callback safety also assumes the PWM core guarantees valid parent-device state during ops.
- Study notes: the design cleanly splits consumer APIs (`Device::set_waveform/get_waveform/...`) from driver-provider APIs (`PwmOps`, `Chip::new/register`). `UnregisteredChip` is a one-shot staging type that prevents double registration and then hands cleanup to devres.
