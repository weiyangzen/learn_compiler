# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser_types_internal.h

Source group: `group-001379-28ac30415340`
Grouped report: `Docs/researches/groups/group-001379-28ac30415340_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser_types_internal.h`
- Purpose: internal type definitions for the legacy parser implementation.
- Important symbols: `struct atom_data_revision`, `struct object_info_table`, `enum spread_spectrum_id`, `struct bios_parser`, `BP_FROM_DCB`.
- Configuration: `object_info_table` unions `ATOM_OBJECT_HEADER *v1_1` with `ATOM_OBJECT_HEADER_V3 *v1_3`, matching the revision split used in `bios_parser.c`.
- Dependencies: `dc_bios_types.h`, helper declarations, command-table types referenced by `cmd_helper` and `cmd_tbl`.
- Integration role: defines the concrete container that embeds `struct dc_bios` and carries parser-private state such as table offsets, master-data-table pointer, and command helpers.
- Risks: revision-specific union members require callers to respect `object_info_tbl.revision`; misuse would reinterpret BIOS tables incorrectly.
- Study notes: read this before `bios_parser.c`; it explains what `BP_FROM_DCB` returns and why parser code can treat `dc_bios` as a polymorphic front object.
