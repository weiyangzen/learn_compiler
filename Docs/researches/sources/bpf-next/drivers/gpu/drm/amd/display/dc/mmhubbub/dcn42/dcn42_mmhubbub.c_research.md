# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn42/dcn42_mmhubbub.c

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn42/dcn42_mmhubbub.c`
- Purpose: DCN4.2 specialization containing only FGCG control.
- Key symbols: `dcn42_mmhubbub_set_fgcg()`.
- Dependencies: includes DCN3.5 register layout and uses the same `MMHUBBUB_CLOCK_CNTL` field.
- Integration/risk/study notes: this file is effectively a forward-compatible alias of the DCN3.5 FGCG operation. The very small diff suggests most DCN4.2 MMHUBBUB behavior is inherited outside this subset.
