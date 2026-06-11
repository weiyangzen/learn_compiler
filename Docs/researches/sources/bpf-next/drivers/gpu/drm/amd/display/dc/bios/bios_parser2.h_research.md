# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser2.h

Source group: `group-001379-28ac30415340`
Grouped report: `Docs/researches/groups/group-001379-28ac30415340_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser2.h`
- Purpose: public constructor declaration for the newer firmware parser.
- Important symbols: `firmware_parser_create(struct bp_init_data *init, enum dce_version dce_version)`.
- Dependencies: same forward-declared external types as `bios_parser.h`.
- Integration role: first-choice constructor called by `dal_bios_parser_create`; its failure triggers fallback to the legacy parser.
- Risks: none in logic; same include-order dependency pattern as the legacy header.
- Study notes: useful mainly for understanding parser selection flow in the interface layer.
