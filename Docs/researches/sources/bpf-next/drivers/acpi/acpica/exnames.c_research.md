# Research: sources/bpf-next/drivers/acpi/acpica/exnames.c

Source group: `group-001023-765ece4f95e4`
Grouped report: `Docs/researches/groups/group-001023-765ece4f95e4_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exnames.c`
- Purpose: AML namestring extraction/parsing from raw AML bytecode.
- Important symbols: `acpi_ex_allocate_name_string()` preallocates enough space for root/parent prefixes plus Dual/MultiName prefixes and segments; `acpi_ex_name_segment()` validates and appends a 4-char ACPI name segment, rejecting leading digits and malformed short segments; `acpi_ex_get_name_string()` parses root (`\`), parent (`^`), dual-name, multi-name, null-name, and simple segment forms, with special rules forbidding prefixes for field-unit-associated names.
- Dependencies: AML prefix constants, name validation helpers, ACPICA allocation/logging utilities.
- Integration role: scanner/parser helper used when loading/executing AML that carries encoded namespace paths.
- Risks: malformed prefixed names convert `AE_CTRL_PENDING` into `AE_AML_BAD_NAME`; memory ownership of the returned name string is on the caller.
- Study notes: this file is about AML encoding, not namespace lookup; it turns bytecode names into canonical strings for later resolution.
