# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn30/dcn30_dccg.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn30/dcn30_dccg.h`
- Purpose: DCN3.0 register-list/mask extension header on top of the DCN2 base.
- Important symbols/config: `DCCG_REG_LIST_DCN30` adds `HDMICHARCLK` and `PHY*SYMCLK` clock-control registers; `DCCG_MASK_SH_LIST_DCN3` adds associated field mappings; declares `dccg3_create` and `dccg30_create`.
- Dependencies/integration/risk: includes `dcn20/dcn20_dccg.h`; it bridges newer clock domains into the shared DCCG plumbing. Risk is register-schema drift across generations hidden behind similarly named macros.
