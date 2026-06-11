# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn32/dcn32_mmhubbub.h

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn32/dcn32_mmhubbub.h`
- Purpose: DCN3.2 register/mask definitions for MMHUBBUB, including warmup-related registers.
- Key symbols/config: `MCIF_WB_COMMON_REG_LIST_DCN32`, `MCIF_WB_COMMON_MASK_SH_LIST_DCN32`, constructor prototype.
- Dependencies: builds on both `dcn20_mmhubbub.h` and `dcn30_mmhubbub.h`.
- Integration/risk/study notes: this header is the generation bridge where older MCIF concepts meet newer MMHUBBUB warmup controls.
