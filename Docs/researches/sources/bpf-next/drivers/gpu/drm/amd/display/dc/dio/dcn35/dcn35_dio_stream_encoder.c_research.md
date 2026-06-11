# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn35/dcn35_dio_stream_encoder.c

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn35/dcn35_dio_stream_encoder.c`
Purpose: DCN3.5 stream encoder adapts the stream side to split FE control, explicit stream-to-link mapping, FIFO enable/disable with FE clocks, and HDMI TMDS encoding flags. Important symbols: `enc35_stream_encoder_{dvi,hdmi}_set_stream_attribute`, `enc35_stream_encoder_enable`, `enc35_stream_encoder_dp_unblank`, `enc35_stream_encoder_map_to_link`, `enc35_{enable,disable}_fifo`, and `enc35_get_pixels_per_cycle`; `dcn35_str_enc_funcs` extends prior vtables with `enable_stream`, `map_stream_to_link`, and `get_pixels_per_cycle`. Dependencies/integration: reuses DCN314 FIFO/blank helpers and DCN30 packet/audio/DSC helpers, but adds FE clock/enable register management and stream-mapper programming. Risks/study notes: enable sequencing now spans both FE clocking and FIFO state, so ordering bugs are more likely than in DCN32; HDMI setup additionally programs `TMDS_PIXEL_ENCODING`/`TMDS_COLOR_FORMAT`, which is a visible generation-specific divergence.
