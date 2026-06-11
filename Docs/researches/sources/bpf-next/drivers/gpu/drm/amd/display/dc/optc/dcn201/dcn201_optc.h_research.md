# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn201/dcn201_optc.h

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn201/dcn201_optc.h`
- Purpose: DCN2.01 OPTC register/mask list wrapper around the shared DCN schema.
- Important symbols: `TG_COMMON_REG_LIST_DCN201`, `TG_COMMON_MASK_SH_LIST_DCN201`, `dcn201_timing_generator_init`.
- Dependencies: includes `dcn20/dcn20_optc.h`.
- Integration role: trims the register list to what this ASIC variant needs while still leaning on the shared DCN10/DCN20 field infrastructure.
- Risks: `TG_COMMON_MASK_SH_LIST_DCN201` includes `OPTC_DWB1_SOURCE_SELECT` twice, which is a visible copy/paste maintenance hazard. The header exposes DSC fields but not the broader DCN20 DWB/pipe-status surface.
- Study notes: this header mainly documents which DCN2.0-era features remain relevant on DCN2.01.
