# Research: sources/bpf-next/include/uapi/sound/snd_sst_tokens.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/uapi/sound/snd_sst_tokens.h`
Purpose: Intel SST/SKL topology token namespace used in manifests and widget private data. It is mostly a flat ABI enum; notable study point is the preserved typo alias `SKL_TKL_U32_D0I3_CAPS`, which exists for compatibility and must not be “fixed” in consumers.
