# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn201/dcn201_dccg.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn201/dcn201_dccg.h`
- Purpose: declaration header for the DCN2.01 DCCG factory.
- Important symbols/config: includes `dcn20/dcn20_dccg.h` and declares `dccg201_create`.
- Dependencies/integration/risk: pure specialization header; all register/type machinery is inherited from DCN2.0. Study note: no extra register-list macros means this ASIC reuses the base register schema.
