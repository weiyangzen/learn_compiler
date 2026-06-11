# Research: sources/bpf-next/rust/kernel/pci/id.rs

Source group: `group-004166-009ce0a5fc64`
Grouped report: `Docs/researches/groups/group-004166-009ce0a5fc64_research.md`

## `sources/bpf-next/rust/kernel/pci/id.rs`
- Purpose: typed PCI class-code and vendor-ID catalog with formatting and mask helpers.
- Important symbols: `Class(u32)`, `ClassMask::{Full, ClassSubclass}`, `Vendor(u16)`, `Class::to_24bit_class`, `TryFrom<u32> for ClassMask`, and the large macro-generated constant sets plus `Display` implementations.
- Dependencies/integration: values come from `bindings::PCI_CLASS_*` and `bindings::PCI_VENDOR_ID_*`; consumed by `pci::DeviceId` constructors and device inspection methods.
- Risks: class normalization is intentionally asymmetric: 16-bit class constants are shifted into 24-bit storage, while already-24-bit values are left as-is. Matching code must respect that convention or it will miscompare.
- Study notes: known class/vendor constants print symbolic names through `Display`; unknown values fall back to hex via `Debug`, which is useful for diagnostics without losing raw identity.
