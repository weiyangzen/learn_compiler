# Research: sources/bpf-next/drivers/acpi/acpica/utstrsuppt.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utstrsuppt.c`
Purpose: low-level string-to-integer conversion primitives shared by higher-level ACPICA parsing and runtime coercion APIs.

Important symbols/configuration: base-specific converters `acpi_ut_convert_octal_string`, `acpi_ut_convert_decimal_string`, `acpi_ut_convert_hex_string`; prefix/whitespace helpers `acpi_ut_remove_leading_zeros`, `acpi_ut_remove_whitespace`, `acpi_ut_detect_hex_prefix`, `acpi_ut_remove_hex_prefix`, `acpi_ut_detect_octal_prefix`; internal overflow helpers `acpi_ut_insert_digit`, `acpi_ut_strtoul_multiply64`, `acpi_ut_strtoul_add64`.

Dependencies/integration: uses `acpi_ut_short_divide` for overflow prechecks, `acpi_ut_ascii_char_to_hex`, and global integer-width policy `acpi_gbl_integer_bit_width`. Higher-level frontends in `utstrtoul64.c` build on these routines.

Risks: runtime and compiler builds intentionally diverge on invalid-digit handling; non-digit terminates quietly at runtime but produces specific parse errors under `ACPI_ASL_COMPILER`. Overflow rules also vary depending on current global integer width.

Study notes: multiplication/addition helpers explicitly enforce both 64-bit and optional 32-bit limits, which is the main correctness hook for ACPICA numeric parsing.
