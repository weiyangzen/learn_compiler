# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn35/dcn35_mmhubbub.c

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn35/dcn35_mmhubbub.c`
- Purpose: thin DCN3.5 specialization layer over DCN3.2, adding control of MMHUBBUB fine-grain clock gating.
- Key symbols: `dcn35_mmhubbub_construct()`, `dcn35_mmhubbub_set_fgcg()`.
- Dependencies: reuses DCN3.2 constructor and register programming style.
- Integration/risk/study notes: minimal code, but it exposes a new power/perf tuning bit (`MMHUBBUB_FGCG_REP_DIS`). This is a typical pattern where later generations mostly inherit prior behavior and add small clock/power knobs.
