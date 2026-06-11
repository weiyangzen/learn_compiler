# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn42/dcn42_dio_stream_encoder.h

Source group: `group-001397-4dcb9f1f6a76`
Grouped report: `Docs/researches/groups/group-001397-4dcb9f1f6a76_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn42/dcn42_dio_stream_encoder.h`
- Purpose/integration: declarations and register-field list for DCN42 stream encoder support, especially APG-related audio control fields absent from DCN401.
- Key symbols/deps: `SE_COMMON_MASK_SH_LIST_DCN42(mask_sh)` mirrors the `.c` register usage and adds `DIG_FE_AUDIO_CNTL` fields; prototypes expose constructor, audio clock toggle, and HDMI reset helper.
- Risks/study notes: this header documents the architectural delta from DCN401; check it first when porting stream-encoder changes across generations.
