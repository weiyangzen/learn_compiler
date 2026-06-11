# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/opp/dcn20/dcn20_opp.h

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/opp/dcn20/dcn20_opp.h`
- Purpose: DCN2.0 OPP register/mask definitions and public API additions for DPG and 4:2:2 handling.
- Important symbols: `TO_DCN20_OPP`, `OPP_DPG_REG_LIST`, `OPP_REG_LIST_DCN20`, `OPP_REG_VARIABLE_LIST_DCN2_0`, `OPP_DPG_MASK_SH_LIST`, `OPP_MASK_SH_LIST_DCN20`, `OPP_DCN20_REG_FIELD_LIST`; structs `dcn20_opp_registers`, `dcn20_opp_shift`, `dcn20_opp_mask`, `dcn20_opp`.
- Dependencies: includes `dcn10/dcn10_opp.h` and therefore inherits all DCN10 field/register definitions.
- Integration role: extends the register schema with DPG registers and `FMT_422_CONTROL`, enabling the DCN20-specific `.c` code to use the same helper macros as DCN10.
- Risks: many generation-specific fields coexist in a single struct hierarchy, so incorrect casting between DCN10/DCN20/DCN35 layouts would be dangerous. `DSCRM_DSC_FORWARD_CONFIG` is stored for readback but not programmed here.
- Study notes: compare this header to DCN10 to see what the hardware gained: DPG, 4:2:2 edge control, and DSC-forward-state visibility.
