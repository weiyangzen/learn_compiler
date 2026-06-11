# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn21/dcn21_dccg.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn21/dcn21_dccg.h`
- Purpose: declaration header for the DCN2.1 DCCG factory.
- Important symbols/config: declares `dccg21_create`.
- Dependencies/integration/risk: minimal header with no extra schema macros, so most implementation detail lives in the `.c` and inherited DCN2 headers. Study note: the real specialization is behavioral, not structural.
