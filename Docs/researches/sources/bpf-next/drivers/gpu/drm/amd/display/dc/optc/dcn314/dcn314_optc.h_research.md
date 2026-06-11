# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn314/dcn314_optc.h

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn314/dcn314_optc.h`
- Purpose: register-list and mask/shift description header for DCN3.14 OPTC.
- Important symbols: `OPTC_COMMON_REG_LIST_DCN3_14(inst)`, `OPTC_COMMON_MASK_SH_LIST_DCN3_14(mask_sh)`, `dcn314_timing_generator_init()`.
- Dependencies: builds on `dcn10/dcn10_optc.h` and the DAL register-description macros.
- Integration role: provides the register schema needed for `dcn314_optc.c` and for static register-table construction elsewhere in the resource code.
- Risks/study notes: largely mirrors DCN3.1 with a few field additions like `OTG_H_TIMING_DIV_MODE_MANUAL`; duplicated `OTG_GLOBAL_CONTROL1/2` entries also appear here, so syncing with silicon headers is a likely maintenance hotspot.
