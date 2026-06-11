# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn10/dcn10_dpp.h

Source group: `group-001418-20494885642d`
Grouped report: `Docs/researches/groups/group-001418-20494885642d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn10/dcn10_dpp.h`
- Purpose: central DCN1 DPP interface/header. It defines register-list macros, shift/mask field inventories, the `dcn10_dpp` object layout, and prototypes for scaler, cursor, degamma/regamma, CSC, gamut-remap, and construction routines.
- Important symbols: `TO_DCN10_DPP`, `LB_TOTAL_NUMBER_OF_ENTRIES`, `LB_BITS_PER_ENTRY`, `TF_REG_LIST_DCN10`, `TF_REG_LIST_SH_MASK_DCN10`, `TF_REG_FIELD_LIST`, `dcn_dpp_shift`, `dcn_dpp_mask`, `dcn_dpp_registers`, `dcn10_dpp`, and `enum dcn10_input_csc_select`.
- Configuration model: the file builds a generated-register abstraction through `tf_regs`, `tf_shift`, and `tf_mask`; all implementation files use these tables instead of hardcoded register offsets/bitfields.
- Dependencies: includes `dpp.h`; all other type use here (`scaler_data`, `pwl_params`, cursor/color structs, `lb_memory_config`) must come from that dependency chain.
- Integration role: this is the ABI surface for `dcn10_dpp_cm.c` and `dcn10_dpp_dscl.c`, and later generations reuse large parts of its field/register vocabulary.
- Risks: the register/field macro inventory is very large and manually curated; naming workarounds like `TF2_SF` show register-name inconsistencies; the TODO on tap counts means some line-buffer sizing assumptions are knowingly provisional.
