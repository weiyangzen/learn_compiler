# Research: sources/bpf-next/rust/kernel/pci.rs

Source group: `group-004166-009ce0a5fc64`
Grouped report: `Docs/researches/groups/group-004166-009ce0a5fc64_research.md`

## `sources/bpf-next/rust/kernel/pci.rs`
- Purpose: primary Rust PCI bus abstraction layer covering driver registration, device IDs, typed `pci_dev` access, and re-exports for BAR/config/IRQ helpers.
- Important symbols: `Adapter<T: Driver>` implementing generic driver-registration traits, `module_pci_driver!`, `DeviceId` constructors (`from_id`, `from_class`, `from_class_and_vendor`), `Driver` trait, `Device<Ctx>`, and re-exported `Bar`, `ConfigSpace`, `IrqVector`, `Vendor`, `Class`, etc.
- Dependencies/integration: plugs into generic kernel Rust driver framework (`driver`, `device`, `device_id`, `ThisModule`), stores Rust driver state via `set_drvdata`, and bridges probe/remove callbacks from the PCI core.
- Risks: probe/remove soundness depends on the invariant that `remove_callback` only runs after successful probe storing `Pin<KBox<T>>`. Raw conversions between `device::Device` and `pci::Device` rely on bus-type checks and `container_of!`.
- Study notes: `DeviceId`’s `RawDeviceIdIndex` implementation uses `driver_data` as the Rust table-info index, mirroring the shared id-table pattern used across buses. `Device<Core>` exposes enable/bus-master helpers; `Device<Bound>` gets richer I/O/IRQ helpers in submodules.
