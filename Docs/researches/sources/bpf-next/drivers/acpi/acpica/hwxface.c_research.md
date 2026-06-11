# Research: sources/bpf-next/drivers/acpi/acpica/hwxface.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/hwxface.c`
- Purpose: public hardware-facing ACPICA APIs for reset, generic GAS read/write, bit-register access, and sleep-type extraction from `\_Sx`.
- Important symbols: `acpi_reset`, `acpi_read`, `acpi_write`, `acpi_read_bit_register`, `acpi_write_bit_register`, `acpi_get_sleep_type_data`.
- Important configuration: reduced-hardware build excludes bit-register helpers; reset only supported for FADT reset register in memory or system I/O, not PCI config.
- Dependencies: low-level `acpi_hw_read/write`, `acpi_hw_register_read/write`, `acpi_hw_get_bit_register_info`, raw hardware lock APIs, namespace evaluation via `acpi_ns_evaluate`.
- Integration role: exported API boundary between ACPICA internals and external consumers needing hardware register or sleep-package access.
- Risks: `acpi_write_bit_register` performs RMW under raw lock and treats PM1 status specially; `acpi_get_sleep_type_data` tolerates non-spec two-integer packages, so firmware quirks are normalized here.
- Study notes: `_Sx` package parsing accepts either one encoded integer or separate A/B integers; `_Sx` absence returns success path through `AE_NOT_FOUND` cleanup without forcing a value.
