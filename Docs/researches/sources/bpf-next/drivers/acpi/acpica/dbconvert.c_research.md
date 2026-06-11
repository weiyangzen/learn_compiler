# Research: sources/bpf-next/drivers/acpi/acpica/dbconvert.c

Source group: `group-001020-30c73c2c3035`
Grouped report: `Docs/researches/groups/group-001020-30c73c2c3035_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dbconvert.c`
- Purpose: debugger-side conversion between command-line tokens and external `union acpi_object` values, plus `_PLD` encode/decode test helpers.
- Important symbols: `acpi_db_hex_char_to_value`, `acpi_db_convert_to_buffer`, `acpi_db_convert_to_package`, `acpi_db_convert_to_object`, `acpi_db_encode_pld_buffer`, `acpi_db_dump_pld_buffer`.
- Dependencies/integration: uses tokenizer output from `dbinput.c`, numeric conversion from `acpi_ut_strtoul64`, ACPICA allocation/free helpers, and PLD packing macros / `acpi_decode_pld_buffer`.
- Risks: package parsing is bounded by `DB_DEFAULT_PKG_ELEMENTS` (33 allocated slots, loop uses `-1`), so debugger input beyond that is truncated by design. Buffer parsing assumes pairs of hex digits separated by spaces/commas and does not handle escape syntax.
- Study notes: `_PLD` support is effectively a self-check harness: decode firmware buffer, re-encode it, compare bytes, then print decoded fields. That makes it useful for validating PLD macro semantics.
