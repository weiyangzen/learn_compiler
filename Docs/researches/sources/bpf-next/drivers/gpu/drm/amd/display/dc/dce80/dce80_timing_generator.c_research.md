# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce80/dce80_timing_generator.c

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce80/dce80_timing_generator.c`
DCE8 timing-generator implementation is mostly a thin specialization of the DCE11 timing-generator layer: `dce80_timing_generator_program_timing()` adds `program_pix_dur()` for DMIF arbitration timing when not using VBIOS, `dce80_timing_generator_enable_advanced_request()` tweaks `CRTC_START_LINE_CONTROL`, and `dce80_tg_funcs` mostly delegates to `dce110_*` helpers. Important integration points are register-offset derivation via `reg_offsets[]`, `CRTC_REG/DCP_REG/DMIF_REG`, and constructor wiring in `dce80_timing_generator_construct()`. Risks/study notes: this file is inheritance-heavy, so real behavior lives in `dce110_*`; several constants/enums appear unused in the visible slice, and `MAX_V_TOTAL` uses a suspicious `_MASKhw` token while the constructor uses the normal mask.
