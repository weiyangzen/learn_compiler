# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn20/dcn20_stream_encoder.h

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn20/dcn20_stream_encoder.h`
Purpose: DCN2 stream-encoder interface and register-description header; it extends DCN1 stream encoder support with DSC, dynamic metadata, extra HDMI generic packet controls, and DP secondary-packet framing. Important symbols: `SE_DCN2_REG_LIST` and `SE_COMMON_MASK_SH_LIST_DCN20` enumerate the MMIO registers/bitfields a DCN2 encoder implementation needs; exported entry points are `dcn20_stream_encoder_construct`, `enc2_stream_encoder_dp_set_stream_attribute`, `enc2_stream_encoder_dp_unblank`, `enc2_set_dynamic_metadata`, and `enc2_get_fifo_cal_average_level`. Dependencies/integration: it layers on `stream_encoder.h` plus `dcn10_stream_encoder.h`, so later DCN3x implementations can reuse DCN2 DP attribute/unblank/dynamic-metadata logic through function tables. Risks/study notes: this file is declarative only, but the macro list shows the contract later C files must satisfy exactly; mismatched register tables or mask tables would surface as runtime programming bugs rather than compile-time errors.
