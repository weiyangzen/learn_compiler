# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn30/dcn30_dio_stream_encoder.h

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn30/dcn30_dio_stream_encoder.h`
Purpose: DCN3 stream-encoder register/mask header and public prototype surface. Important symbols: `SE_DCN3_REG_LIST` enumerates a larger HDMI generic packet bank, DSC, metadata, FIFO status, and clock-pattern registers; `SE_COMMON_MASK_SH_LIST_DCN30` provides the bitfield map consumed by `reg_helper` macros; prototypes expose the packet/audio/DSC helpers implemented in the C file. Dependencies/integration: includes DCN30 VPG/AFMT plus DCN20 stream-encoder base types, making it the generation-specific descriptor that construct-time code passes into `dcn10_stream_encoder`. Risks/study notes: the macro list contains duplicated register names such as `DP_SEC_METADATA_TRANSMISSION`, `HDMI_METADATA_PACKET_CONTROL`, and `DIG_FE_CNTL`; that may be intentional tolerance or macro-maintenance drift.
