# Research: sources/bpf-next/drivers/acpi/acpica/utuuid.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utuuid.c`
Purpose: converts between 36-character UUID strings and 16-byte UUID buffers for ACPICA tools/apps.

Important symbols/configuration: `acpi_gbl_map_to_uuid_offset[]` encodes the byte-order mapping; conversion functions are `acpi_ut_convert_string_to_uuid` and `acpi_ut_convert_uuid_to_string`. File is only built for compiler/exec/help applications.

Dependencies/integration: uses `acpi_ut_ascii_char_to_hex` and `acpi_ut_hex_to_ascii_char`, plus UUID layout constants such as `UUID_BUFFER_LENGTH`, `UUID_HYPHEN*_OFFSET`, and `UUID_STRING_LENGTH`.

Risks: `acpi_ut_convert_string_to_uuid` assumes the input is a correctly formatted 36-byte UUID and performs no validation. Reverse conversion validates only non-NULL pointers, not buffer sizes.

Study notes: the mapping matches ACPI `to_UUID` byte ordering rather than naïve left-to-right hex parsing.
