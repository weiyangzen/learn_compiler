# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn401/dcn401_dio_stream_encoder.h

Source group: `group-001397-4dcb9f1f6a76`
Grouped report: `Docs/researches/groups/group-001397-4dcb9f1f6a76_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn401/dcn401_dio_stream_encoder.h`
- Purpose/integration: declaration surface for the DCN401 stream encoder plus the register-field mask/shift list macro used by ASIC-specific register tables.
- Key symbols/deps: `SE_COMMON_MASK_SH_LIST_DCN401(mask_sh)` enumerates every field touched by the `.c` file, including DP pixel format/MSA, HDMI packets, metadata, FE/FIFO, and stream mapper; prototypes expose constructor and the exported helpers used by later generations.
- Risks/study notes: this header is ABI-like glue between generated register definitions and runtime code; missing fields here will silently break `REG_UPDATE/GET` callsites, so keep it in sync with any added register accesses.
