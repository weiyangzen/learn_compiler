# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser.h

Source group: `group-001379-28ac30415340`
Grouped report: `Docs/researches/groups/group-001379-28ac30415340_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser.h`
- Purpose: minimal public constructor declaration for the legacy parser.
- Important symbols: `bios_parser_create(struct bp_init_data *init, enum dce_version dce_version)`.
- Dependencies: `struct dc_bios`, `struct bp_init_data`, and `enum dce_version` must be provided by included callers; this header deliberately avoids pulling them in directly.
- Integration role: lets the interface layer instantiate the legacy parser when the newer firmware parser rejects the ROM format.
- Risks: none in logic; the file is intentionally thin and depends on caller include ordering for type completeness.
- Study notes: this header matters mostly because `bios_parser_interface.c` uses it for fallback construction.
