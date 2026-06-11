# Research: sources/bpf-next/drivers/acpi/acpica/uthex.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/uthex.c`
Purpose: ASCII/hex conversion helpers. Key symbols: `acpi_ut_hex_to_ascii_char`, `acpi_ut_ascii_to_hex_byte`, `acpi_ut_ascii_char_to_hex`, backed by a local uppercase lookup table. Dependencies: character classification and a shift helper. Integration role: utility support for parser/disassembler-style numeric formatting and input decoding. Risks/study notes: `acpi_ut_ascii_char_to_hex` assumes caller already validated the character class; `acpi_ut_ascii_to_hex_byte` enforces exactly two hex digits and returns `AE_BAD_HEX_CONSTANT` on invalid input.
