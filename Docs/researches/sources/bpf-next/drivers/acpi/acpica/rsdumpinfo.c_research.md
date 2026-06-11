# Research: sources/bpf-next/drivers/acpi/acpica/rsdumpinfo.c

Source group: `group-001027-6375e2bfe359`
Grouped report: `Docs/researches/groups/group-001027-6375e2bfe359_research.md`

## `sources/bpf-next/drivers/acpi/acpica/rsdumpinfo.c`
Purpose: static metadata tables that describe how each resource or `_PRT` structure should be displayed by debugger/disassembler code.

Important symbols/configuration:
- `acpi_rs_dump_*` arrays per resource class.
- Shared macro tables like `ACPI_RS_DUMP_COMMON_SERIAL_BUS`.
- Offset helpers `ACPI_RSD_OFFSET`, `ACPI_PRT_OFFSET`.

Dependencies:
- Used by `rsdump.c` and dispatch tables in `rsinfo.c`.
- References many decode-string globals such as `acpi_gbl_he_decode`, `acpi_gbl_sbt_decode`, etc.

Integration role:
- Declarative schema for debug rendering. It centralizes field order, labels, and enum decoders.

Risks:
- This file is effectively ABI-sensitive to internal struct layouts; any field renames/reordering require table maintenance.
- First entry in every table encodes table length, so accidental edits to entry order or count break dumping.

Study notes:
- Tables cover both classic descriptors and newer GPIO/pin/serial-bus resources, showing ACPICA’s consistent table-driven design across generations.
- For serial buses, common fields are macro-expanded to keep subtype tables aligned.
