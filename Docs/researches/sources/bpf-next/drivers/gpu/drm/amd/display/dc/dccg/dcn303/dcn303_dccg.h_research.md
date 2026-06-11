# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn303/dcn303_dccg.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn303/dcn303_dccg.h`
- Purpose: header-only register-schema specialization for DCN3.03.
- Important symbols/config: `DCCG_REG_LIST_DCN3_03` reduces the block to two `DPPCLK_DTO_PARAM`s, two OTGs, and a few common control registers; `DCCG_MASK_SH_LIST_DCN3_03` provides the corresponding field mappings.
- Dependencies/integration/risk: includes `dcn30/dcn30_dccg.h`; like `dcn302_dccg.h`, it supplies generation-specific register metadata to shared DCCG code. Study note: the compact register set strongly suggests a smaller display pipeline count for this ASIC subset.
