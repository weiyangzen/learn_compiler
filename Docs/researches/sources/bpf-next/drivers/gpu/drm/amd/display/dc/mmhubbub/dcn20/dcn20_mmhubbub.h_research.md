# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn20/dcn20_mmhubbub.h

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn20/dcn20_mmhubbub.h`
- Purpose: DCN2.0 MMHUBBUB register/mask/shift schema plus constructor and helper declarations.
- Key symbols/config: large register list macros (`MCIF_WB_COMMON_REG_LIST_DCN2_0`, `MCIF_WB_COMMON_MASK_SH_LIST_DCN2_0`, `MCIF_WB_REG_FIELD_LIST_DCN2_0`), `struct dcn20_mmhubbub`, `TO_DCN20_MMHUBBUB`.
- Dependencies: the macro lists are consumed by ASIC-specific register tables elsewhere; this header depends on `mcif_wb` base types.
- Integration/risk/study notes: mostly ABI/configuration metadata. Accuracy of field lists is critical because all `.c` register access is generated through these masks and shifts.
