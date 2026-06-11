# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn35/dcn35_dio_stream_encoder.h

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn35/dcn35_dio_stream_encoder.h`
Purpose: DCN3.5 stream-encoder register/mask header. Important symbols: `SE_DCN35_REG_LIST` adds `DIG_FE_EN_CNTL`, `DIG_FE_CLK_CNTL`, `STREAM_MAPPER_CONTROL`, and FIFO control; `SE_COMMON_MASK_SH_LIST_DCN35` defines FE enable/mode/clock and mapper target fields in addition to the usual HDMI/DP/metadata controls; prototypes expose constructor plus FIFO helpers. Dependencies/integration: extends the familiar DCN30/DCN20 stream-encoder type stack with a more explicit FE register model. Risks/study notes: the macro text visibly ends with a trailing comma before the next declaration, which is syntactically fragile and worth checking in the real preprocessed context; this header is central to understanding the FE/BE split introduced by DCN35.
