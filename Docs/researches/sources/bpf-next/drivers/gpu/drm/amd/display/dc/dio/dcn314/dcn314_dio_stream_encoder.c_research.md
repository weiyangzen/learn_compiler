# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn314/dcn314_dio_stream_encoder.c

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn314/dcn314_dio_stream_encoder.c`
Purpose: DCN3.14 stream encoder adds explicit DIG FIFO management and revises DP unblank/DSC handling for newer hardware. Important symbols: `enc314_reset_fifo`, `enc314_enable_fifo`, `enc314_disable_fifo`, and `enc314_is_fifo_enabled` manage the resync FIFO; `enc314_stream_encoder_dp_unblank` computes `Mvid/Nvid`, resets DP steer FIFO, enables video, then enables FIFO; `enc314_dp_set_dsc_config` reduces DSC programming to mode-only because bytes-per-pixel/slice-width registers are gone; `enc314_set_dig_input_mode` programs pixel packing. Dependencies/integration: reuses the DCN30 packet/audio helpers and DCN20 DP stream-attribute helpers, but swaps in a different function table `dcn314_str_enc_funcs`. Risks/study notes: FIFO enablement is explicitly tied to blank/unblank and BIOS-bypass paths, so race/order bugs would show as corruption rather than hard failure; the helper `is_two_pixels_per_containter` is visibly misspelled but internally consistent.
