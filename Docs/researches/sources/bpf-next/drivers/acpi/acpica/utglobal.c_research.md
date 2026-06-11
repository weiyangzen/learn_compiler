# Research: sources/bpf-next/drivers/acpi/acpica/utglobal.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utglobal.c`
Purpose: define static/global ACPICA data tables and exported globals. Key symbols: sleep-state name arrays, predefined namespace names (`_SB_`, `_TZ_`, `_REV`, `_OSI`, etc.), fixed-register metadata (`acpi_gbl_bit_register_info`, `acpi_gbl_fixed_event_info`), PLD string tables, exported globals like `acpi_gbl_FADT`, `acpi_dbg_level`, `acpi_dbg_layer`. Dependencies: many compile-time feature guards such as `!ACPI_REDUCED_HARDWARE`, `ACPI_DISASSEMBLER`, `ACPI_ASL_COMPILER`. Integration role: central constant-data anchor used across namespace initialization, event handling, debugging, and public symbol export. Risks/study notes: these arrays are ABI-like internal contracts keyed by enum order; comments document intentionally non-spec-obvious choices such as `_REV` always returning 2.
