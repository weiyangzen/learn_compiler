# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn10/dcn10_optc.h

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn10/dcn10_optc.h`
- Purpose: large shared register-schema header for DCN OPTC blocks, including base DCN1.0 definitions and later-generation field/register extensions up through DCN42.
- Important symbols: `DCN10TG_FROM_TG`, `TG_COMMON_REG_LIST_DCN*`, `OPTC_REG_VARIABLE_LIST_DCN`, `OPTC_REG_VARIABLE_LIST_DCN42`, `TG_COMMON_MASK_SH_LIST_DCN*`, `TG_REG_FIELD_LIST*`; structs `dcn_optc_registers`, `dcn_optc_shift`, `dcn_optc_mask`; `dcn10_timing_generator_init`.
- Dependencies: includes `optc.h` and therefore all base timing-generator types.
- Integration role: central metadata source for register addresses, masks, and shift tables used by all generation-specific OPTC implementations in this subset.
- Risks: extreme manual-maintenance burden; duplicate entries are already visible, such as `OTG_DISABLE_STEREOSYNC_OUTPUT_FOR_DP` appearing twice in the mask list. Mixed-generation fields in one header improve reuse but increase the chance of stale or mismatched ASIC tables.
- Study notes: this header is best read as the “hardware schema backbone” for the whole OPTC family. The `.c` files mostly consume these fields through helper macros.
