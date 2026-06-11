# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn314/dcn314_dio_stream_encoder.h

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn314/dcn314_dio_stream_encoder.h`
Purpose: DCN3.14 stream-encoder register/mask header. Important symbols: `SE_DCN314_REG_LIST` removes some older DSC registers and adds `DIG_FIFO_CTRL0`; `SE_COMMON_MASK_SH_LIST_DCN314` adds `DP_PIXEL_PER_CYCLE_PROCESSING_MODE`, FIFO control bits, and `DIG_SYMCLK_FE_ON`; prototypes expose FIFO and updated DP blank/unblank helpers. Dependencies/integration: includes DCN20 stream encoder and DCN30 AFMT/VPG types, matching the hybrid reuse pattern seen in the C file. Risks/study notes: the register list still contains some duplicated entries, but the more important change is that FIFO state becomes part of the stream-encoder contract, not just an implementation detail.
