# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn301/dcn301_dccg.c

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn301/dcn301_dccg.c`
- Purpose: DCN3.01 DCCG factory variant.
- Important symbols/config: `dccg301_funcs` again reuses `dccg2_*` behavior wholesale; `dccg301_create` follows the standard allocator/init pattern.
- Dependencies/integration/risk: depends on `dcn301_dccg.h`; integration is another ASIC-specific binding layer. Study note: the behavior is generic, so the corresponding header’s trimmed register list is the notable specialization.
