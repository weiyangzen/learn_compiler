# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn30/dcn30_dccg.c

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn30/dcn30_dccg.c`
- Purpose: DCN3.0/3 generic DCCG factory layer reusing DCN2 behavior.
- Important symbols/config: `dccg3_funcs` is effectively the DCN2 function table reused unchanged; both `dccg3_create` and `dccg30_create` allocate the same `struct dcn_dccg` and bind identical funcs.
- Dependencies/integration/risk: depends on `dcn30_dccg.h`; integration role is mostly naming/instantiation for newer register maps. Study note: visible behavior change is absent here, so DCN3 differences mostly live in register schemas or later versions.
