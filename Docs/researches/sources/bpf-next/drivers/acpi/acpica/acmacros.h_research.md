# Research: sources/bpf-next/drivers/acpi/acpica/acmacros.h

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpica/acmacros.h`
- Purpose: subsystem-wide macro utilities for casting, endian-safe moves, rounding, bit operations, error-reporting wrappers, opcode-table entry construction, and ASL converter shims.
- Important symbols/config: `ACPI_MOVE_*` families with endian/misalignment variants; power-of-two and bitmask helpers; `ACPI_ERROR_*` wrappers; opcode constructors `ACPI_OP`, `ARG_*`, `ARGI_LIST*`, `ARGP_LIST*`; ASL converter adapter macros under `ACPI_ASL_COMPILER`.
- Dependencies: many macros depend on compile-time endianness, alignment, and feature flags such as `ACPI_BIG_ENDIAN`, `ACPI_MISALIGNMENT_NOT_SUPPORTED`, `ACPI_NO_ERROR_MESSAGES`.
- Integration role: provides the low-level macro vocabulary used throughout ACPICA sources and tables.
- Risks: layout/cast/unaligned access macros are correctness-critical and architecture-sensitive; several macros evaluate arguments multiple times, so callers must avoid side effects.
- Study notes: `ACPI_MOVE_*` and opcode argument-packing macros are especially important for understanding table parsing and AML opcode metadata.
