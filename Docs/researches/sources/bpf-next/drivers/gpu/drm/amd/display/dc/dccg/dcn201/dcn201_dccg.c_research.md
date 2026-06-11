# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn201/dcn201_dccg.c

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn201/dcn201_dccg.c`
- Purpose: DCN2.01 DCCG variant with mostly shared behavior and a VBIOS-owned DPP DTO path.
- Important symbols/config: `dccg201_update_dpp_dto` is intentionally empty (“vbios handles it”); all other function pointers reuse `dccg2_*`, and `dccg201_create` mirrors the base allocator/wiring pattern.
- Dependencies/integration/risk: depends on `dcn201_dccg.h` plus `dcn20/dcn20_dccg.h`; integration is by specialization-through-function-table, not code duplication. Study note: the single no-op override is the meaningful behavioral delta.
