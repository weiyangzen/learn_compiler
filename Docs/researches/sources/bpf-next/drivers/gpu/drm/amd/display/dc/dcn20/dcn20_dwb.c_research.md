# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_dwb.c

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_dwb.c`
Richer DCN2 writeback controller supporting CNV configuration, runtime updates, stereo flags, warmup, and scaler programming. Important functions are `dwb2_enable()/disable()/update()/is_enabled()`, `dwb2_config_dwb_cnv()`, `dwb2_set_stereo()`, `dwb2_set_new_content()`, `dwb2_set_warmup()`, and `dwb2_set_scaler()`; integration relies on the scaler helpers in `dcn20_dwb_scl.c` and double-buffered CNV update locking. Risks/study notes: luma scaling is explicitly rejected, only chroma subsampling-style scaling is allowed, power-gating code is commented out, and coefficient-bank swapping is conditional on `WBSCL_COEF_RAM_SEL` metadata being populated.
