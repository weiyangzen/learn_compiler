# Research: sources/bpf-next/drivers/acpi/acpica/rsmisc.c

Source group: `group-001027-6375e2bfe359`
Grouped report: `Docs/researches/groups/group-001027-6375e2bfe359_research.md`

## `sources/bpf-next/drivers/acpi/acpica/rsmisc.c`
Purpose: generic interpreter for `acpi_rsconvert_info` programs, implementing AML->resource and resource->AML conversion opcodes.

Important symbols/configuration:
- `acpi_rs_convert_aml_to_resource`
- `acpi_rs_convert_resource_to_aml`
- Macro aliases at top (`INIT_RESOURCE_TYPE`, `COMPARE_OPCODE`, etc.) clarify field reuse within `acpi_rsconvert_info`.

Dependencies:
- Heavy use of helpers in `rsutils.c` (`acpi_rs_move_data`, resource-source handling, bitmask encode/decode).
- Shared address handlers from `rsaddr.c`.

Integration role:
- This is the core execution engine for almost every resource conversion table in the subset.

Risks:
- The opcode interpreter is dense and stateful (`item_count`, `flags_mode`, `aml_length`); subtle table mistakes can corrupt lengths or pointers.
- Many cases trust offsets embedded in AML descriptors for GPIO/serial variable data placement.
- Several prior validation checks are present only in `#if 0`, so enforcement may rely on callers or external AML validation.

Study notes:
- ACPICA avoids per-resource handwritten converters by encoding moves, counts, exits, and optional-field logic in tables.
- `flags_mode` suppresses final length rounding for shared flag-only helper tables, which is a key detail for nested conversions.
