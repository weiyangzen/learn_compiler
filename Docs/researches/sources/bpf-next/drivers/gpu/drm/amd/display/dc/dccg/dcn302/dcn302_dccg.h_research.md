# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn302/dcn302_dccg.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn302/dcn302_dccg.h`
- Purpose: header-only register-schema specialization for DCN3.02.
- Important symbols/config: `DCCG_REG_LIST_DCN3_02` uses the common DCN base plus a fifth `DPPCLK` DTO register, and `DCCG_MASK_SH_LIST_DCN3_02` maps the matching enable/DB fields.
- Dependencies/integration/risk: includes `dcn30/dcn30_dccg.h`; there is no local implementation file in this work item, so this header is likely consumed by another shared DCCG implementation. Study note: it encodes “5 DPPs, otherwise common base” succinctly.
