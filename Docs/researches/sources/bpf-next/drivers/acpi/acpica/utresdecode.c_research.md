# Research: sources/bpf-next/drivers/acpi/acpica/utresdecode.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utresdecode.c`
Purpose: static decode-string tables for ACPI resource descriptor pretty-printing.

Important symbols/configuration: exported arrays like `acpi_gbl_bm_decode`, `acpi_gbl_consume_decode`, `acpi_gbl_mem_decode`, serial-bus/GPIO/UART decode tables, and pin/clock string tables. Entire file is gated behind debug/disassembler/debugger build flags.

Dependencies/integration: included by code that dumps or disassembles resource descriptors; it depends only on shared declarations from `acresrc.h`/`accommon.h`.

Risks: purely table-driven; main maintenance risk is staying aligned with enum/bitfield values used by resource dump code and newer ACPI spec keywords.

Study notes: no algorithms here; it is effectively a string ABI for ACPICA diagnostic output.
