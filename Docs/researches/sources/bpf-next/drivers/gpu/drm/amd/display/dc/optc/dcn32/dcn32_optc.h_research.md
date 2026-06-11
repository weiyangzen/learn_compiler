# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn32/dcn32_optc.h

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn32/dcn32_optc.h`
- Purpose: declares DCN3.2 OPTC helpers and the mask/shift schema additions for this generation.
- Important symbols: `OPTC_COMMON_MASK_SH_LIST_DCN3_2(mask_sh)`, `optc32_set_h_timing_div_manual_mode()`, `optc32_get_odm_combine_segments()`, `optc32_set_odm_bypass()`, `optc32_wait_odm_doublebuffer_pending_clear()`, `dcn32_timing_generator_init()`.
- Dependencies: inherits the main OPTC type definitions from `dcn10/dcn10_optc.h`.
- Integration role: adds new field coverage such as `OTG_CURRENT_MASTER_EN_STATE`, `OPTC_DOUBLE_BUFFER_PENDING`, and `OTG_H_TIMING_DIV_MODE_MANUAL`, which the `.c` file actively uses.
- Risks/study notes: this header defines only the mask/shift list, not a full reg-list macro, so consumers must combine it with register lists from another generation or resource description.
