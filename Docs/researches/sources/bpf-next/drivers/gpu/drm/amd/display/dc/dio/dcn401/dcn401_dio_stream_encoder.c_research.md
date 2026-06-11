# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn401/dcn401_dio_stream_encoder.c

Source group: `group-001397-4dcb9f1f6a76`
Grouped report: `Docs/researches/groups/group-001397-4dcb9f1f6a76_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn401/dcn401_dio_stream_encoder.c`
- Purpose/integration: DCN401 stream encoder implementation for DVI/HDMI/DP; wires hardware register programming into `stream_encoder_funcs`, then `dcn401_dio_stream_encoder_construct()` installs that vtable for the display pipeline.
- Key symbols/deps: `enc401_stream_encoder_*` handle HDMI/DVI setup, DP unblank, DP MSA/pixel-format programming, FE enable, metadata, FIFO/input-mode, and stream-to-link mapping; depends on `dcn10_stream_encoder`, BIOS `encoder_control`, `reg_helper` macros, `link_service`, AFMT/VPG hooks, and reused helpers from DCN30/32/35.
- Risks/study notes: much behavior is register-order sensitive (`DP_VID_*`, steer FIFO, `DIG_FIFO_*`, metadata packet lines); several comments mention removed/implicit registers and TODOs, so compare against prior gens when debugging timing, DSC, HDMI scramble, or audio packet regressions.
