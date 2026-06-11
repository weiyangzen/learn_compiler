# Research: sources/bpf-next/rust/kernel/platform.rs

Source group: `group-004166-009ce0a5fc64`
Grouped report: `Docs/researches/groups/group-004166-009ce0a5fc64_research.md`

## `sources/bpf-next/rust/kernel/platform.rs`
- Purpose: Rust platform-bus abstraction covering driver registration, OF/ACPI matching, resource lookup, and IRQ helpers.
- Important symbols: `Adapter<T: Driver>`, `module_platform_driver!`, `Driver` trait with optional `OF_ID_TABLE`/`ACPI_ID_TABLE`, `Device<Ctx>`, memory resource lookup (`resource_by_index/name`, `io_request_by_index/name`), IRQ request/accessor macros, and `TryFrom<&device::Device>` bus downcast.
- Dependencies/integration: sits on top of generic `driver` and `device` infrastructure, plus `of`, `acpi`, `io::Resource/IoRequest`, and generic IRQ registration APIs. Probe path uses shared adapter logic to recover per-ID info from OF/ACPI tables.
- Risks: as with PCI, remove assumes a successful prior probe stored pinned driver data. IRQ and resource lookups depend on C helpers and return kernel errno on failure; “optional” IRQ variants only suppress platform-core logging, not Rust-side errors.
- Study notes: the macro-generated IRQ registration methods are a convenience layer over `IrqRequest` plus `irq::Registration`/`ThreadedRegistration`. `Device<Bound>` is where resource acquisition APIs live, reflecting that binding/probing has completed.
