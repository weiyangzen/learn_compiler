# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn31/dcn31_optc.h

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn31/dcn31_optc.h`
- Purpose: declares the DCN3.1 OPTC interface and the register/mask description macros used to build per-instance register tables.
- Important symbols: `OPTC_COMMON_REG_LIST_DCN3_1(inst)`, `OPTC_COMMON_MASK_SH_LIST_DCN3_1(mask_sh)`, `dcn31_timing_generator_init()`, `optc31_set_drr()`, `optc31_read_otg_state()`, `optc31_read_reg_state()`.
- Dependencies: includes `dcn10/dcn10_optc.h`; macro bodies depend on `SR`, `SRI`, and `SF` conventions from the DAL register-definition system.
- Integration role: header is the hardware-description side of `dcn31_optc.c`; the mask/shift macros feed `tg_regs/tg_shift/tg_mask` tables consumed by `REG_*` helpers.
- Risks/study notes: macro lists are long and error-prone; there are visible duplicate `SRI(OTG_GLOBAL_CONTROL1/2, ...)` entries in the reg list, so this file deserves careful review when register lists change.
