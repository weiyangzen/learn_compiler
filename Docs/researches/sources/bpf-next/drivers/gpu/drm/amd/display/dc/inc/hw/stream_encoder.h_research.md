# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/stream_encoder.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/stream_encoder.h`
- Purpose: declares stream-encoder interfaces for legacy DIG paths and HPO DP stream encoders, including info packets, audio, blank/unblank, DSC, and metadata.
- Important symbols: DP pixel/depth enums, `audio_clock_info`, `encoder_info_frame`, `encoder_unblank_param`, `stream_encoder`/`stream_encoder_funcs`, `enc_state`, `hpo_dp_stream_encoder` and its state/vtable.
- Dependencies/integration: depends on `audio_types.h` and `hw_shared.h`; collaborates with OPP/OPTC timing and link-encoder/link-service code.
- Risks/study notes: a single interface covers HDMI, DVI, LVDS, and DP, so callers must select the right path carefully; DSC and metadata programming add packet-timing complexity; mapping stream-to-link encoder is explicit and likely must stay synchronized with link resource assignment.
