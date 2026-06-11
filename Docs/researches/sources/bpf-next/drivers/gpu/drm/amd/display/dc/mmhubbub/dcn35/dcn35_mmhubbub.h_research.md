# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn35/dcn35_mmhubbub.h

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn35/dcn35_mmhubbub.h`
- Purpose: DCN3.5 register-extension header for MMHUBBUB clock-control fields.
- Key symbols/config: `MCIF_WB_REG_VARIABLE_LIST_DCN3_5`, `MCIF_WB_COMMON_MASK_SH_LIST_DCN3_5`, `struct dcn35_mmhubbub_*`, `dcn35_mmhubbub_set_fgcg()`.
- Dependencies: extends DCN3.2 metadata.
- Integration/risk/study notes: only the clock-control register is added, showing the hardware programming interface is otherwise compatible with the earlier generation.
