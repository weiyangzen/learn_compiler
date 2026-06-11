# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser_types_internal2.h

Source group: `group-001379-28ac30415340`
Grouped report: `Docs/researches/groups/group-001379-28ac30415340_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser_types_internal2.h`
- Purpose: internal type definitions for the newer firmware parser.
- Important symbols: same core shapes as the legacy internal header, but with `display_object_info_table_v1_4/v1_5` and `struct atom_master_data_table_v2_1`.
- Configuration: object-info union switches on minor revisions `4` and `5`, matching `bios_parser2_construct`.
- Dependencies: `dc_bios_types.h`, helper declarations, and command-table types for the newer parser path.
- Integration role: provides the concrete private state layout used by `bios_parser2.c`, including master data table, object-info revision selection, and command-dispatch storage.
- Risks: same union/revision coupling as the old header; code must branch correctly before dereferencing `v1_4` vs `v1_5`.
- Study notes: compare side by side with `bios_parser_types_internal.h` to see the structural continuity between old and new parsers; the major difference is BIOS schema version, not the overall parser architecture.
