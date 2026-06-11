# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn20/dcn20_dpp.h

Source group: `group-001418-20494885642d`
Grouped report: `Docs/researches/groups/group-001418-20494885642d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn20/dcn20_dpp.h`
- Purpose: DCN2 register-definition/header layer. It extends the DCN1 DPP model with blend gamma, shaper LUT, 3D LUT, extra CNV controls, second CSC/gamut-remap banks, OBUF power control, and DCN2-specific enums/prototypes.
- Important symbols: `TF_REG_LIST_DCN20`, `TF_REG_LIST_SH_MASK_DCN20`, `CM_TEST_DEBUG_DATA_STATUS_IDX`, `dcn2_dpp_shift`, `dcn2_dpp_mask`, `dcn2_dpp_registers`, `dcn20_dpp`, `enum dcn20_input_csc_select`, and `enum dcn20_gamut_remap_select`.
- Dependencies: builds directly on `dcn10/dcn10_dpp.h`; all macros assume the shared `SRI`, `TF_SF`, and field-generation conventions used by the AMD display register framework.
- Integration role: provides the typed `tf_regs/tf_shift/tf_mask` layout consumed by `dcn20_dpp.c` and `dcn20_dpp_cm.c`, especially for dual-bank CM programming and 3D LUT access.
- Study notes: the header adds appended registers for `CM_GAMUT_REMAP_B_*` and `CM_ICSC_B_*`, matching DCN2’s explicit A/B buffering model; debug macros expose status extraction from debug index `9`.
- Risks: macro volume is very high and there is visible duplication (`CURSOR_CONTROL` appears twice in `TF_REG_LIST_DCN20`); the field inventory is easy to desynchronize from implementation because most access is name-driven.
