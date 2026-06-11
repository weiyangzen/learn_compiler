# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_factory.h

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_factory.h`
- Purpose: declarations for link object creation/destruction.
- Important symbols: `link_create`, `link_destroy`.
- Dependencies: includes `link_service.h` for `link_init_data` and `dc_link`.
- Integration role: simple public entry point used by the link service factory and likely higher DC initialization code.
- Risks: none in the header itself; lifecycle complexity is in the implementation.
- Study notes: a minimal API hides a substantial amount of BIOS/resource initialization in `link_factory.c`.
