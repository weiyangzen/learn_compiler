# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn314/dcn314_optc.c

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn314/dcn314_optc.c`
- Purpose: DCN3.14 OPTC specialization with updated ODM-memory sizing, phantom CRTC handling, ODM bypass, and manual H-timing-div control.
- Important symbols: `optc314_set_odm_combine()`, `optc314_enable_crtc()`, `optc314_disable_crtc()`, `optc314_phantom_crtc_post_enable()`, `optc314_set_odm_bypass()`, `optc314_set_h_timing_div_manual_mode()`, `dcn314_tg_funcs`, `dcn314_timing_generator_init()`.
- Dependencies: inherits most behavior from `dcn30`, `dcn31`, and older `optc1/2/3` helpers; reuses `optc31_immediate_disable_crtc()`, `optc31_set_drr()`, and shared state readers.
- Integration role: drops into the generic timing-generator interface for DCN3.14 while keeping most legacy behavior unchanged.
- Risks/study notes: disable path is slimmer than DCN3.1/3.2 and does not clear ODM source/memory state or underflow explicitly; ODM memory sizing changed to 2048-pixel chunks and may diverge from neighboring generations if hardware assumptions change.
