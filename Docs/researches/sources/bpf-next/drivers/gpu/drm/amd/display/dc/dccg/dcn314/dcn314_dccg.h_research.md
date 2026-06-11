# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn314/dcn314_dccg.h

Source group: `group-001389-47103085d896`
Grouped report: `Docs/researches/groups/group-001389-47103085d896_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn314/dcn314_dccg.h`
- Purpose: DCN3.14 register/mask description layer, adding fields needed for pixel-rate-div programming, DTBCLK_P control, and the fourth DSC DTO register.
- Important symbols: `DCCG_REG_LIST_DCN314()` adds `OTG_PIXEL_RATE_DIV`, `DTBCLK_P_CNTL`, and `DSCCLK3_DTO_PARAM`; `DCCG_MASK_SH_LIST_DCN314_COMMON(mask_sh)` and `DCCG_MASK_SH_LIST_DCN314(mask_sh)` expose source-select, enable, and gate-disable fields for the new routing model.
- Dependencies: includes `dcn31/dcn31_dccg.h`, so it layers on top of the DCN3.1 interface.
- Integration role: supports the DCN3.14 implementation’s use of per-HPO `DPSTREAMCLKx_EN/SRC_SEL`, DTBCLK_P source programming, and expanded root-gating fields.
- Risks: there is a duplicated `OTG3_PIXEL_RATE_DIVK2` field entry in `DCCG_MASK_SH_LIST_DCN314_COMMON`, which is harmless only if duplicate designated initializers are tolerated as intended. Macro density makes auditing field coverage error-prone.
- Study notes: the macro split into `COMMON` and full lists hints at shared subsets for related ASICs.
