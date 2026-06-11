# Research: sources/bpf-next/drivers/acpi/acpica/achware.h

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpica/achware.h`
- Purpose: hardware-facing ACPICA interfaces for ACPI registers, sleep/wake, GPE hardware, port I/O validation, and optional PCI config support.
- Important symbols/config: `_SST` state constants; `acpi_hw_*` APIs for register read/write, PM1 control, status clearing, legacy/extended sleep, GPE manipulation, and optional `acpi_hw_derive_pci_id()`.
- Dependencies: ACPI GAS/register structs, GPE structs, event-status types, PCI gating via `ACPI_PCI_CONFIGURED`.
- Integration role: abstracts the raw hardware/register layer beneath higher event and interpreter code.
- Risks: compile-time stub for `acpi_hw_derive_pci_id()` returns `AE_SUPPORT`; callers must tolerate reduced functionality; interfaces operate on raw addresses/bit widths, so validation paths are security/stability critical.
- Study notes: pair this with `acevents.h` and the register/mask definitions in `aclocal.h` for the full hardware story.
