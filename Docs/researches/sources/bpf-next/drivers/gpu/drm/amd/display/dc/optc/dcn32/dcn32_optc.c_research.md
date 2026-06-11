# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn32/dcn32_optc.c

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn32/dcn32_optc.c`
- Purpose: DCN3.2 OPTC implementation with ODM helpers, phantom OTG disable, DMUB-aware DRR manual-trigger setup, and double-buffer pending inspection.
- Important symbols: `optc32_set_odm_combine()`, `optc32_get_odm_combine_segments()`, `optc32_wait_odm_doublebuffer_pending_clear()`, `optc32_set_h_timing_div_manual_mode()`, `optc32_disable_phantom_otg()`, `optc32_setup_manual_trigger()`, `optc32_set_drr()`, `dcn32_tg_funcs`.
- Dependencies: adds `dc_dmub_srv.h`; uses `dc->caps.dmub_caps.mclk_sw` and `dc->debug.disable_fams` to decide whether DRR manual triggering is delegated to DMUB.
- Integration role: extends the timing-generator API with ODM-segment querying and pending-clear waits, and becomes the baseline for later DCN3.5/4.01 helpers like H-timing manual mode and ODM pending waits.
- Risks/study notes: `set_drr()` always calls manual-trigger setup even if params are invalid/null, unlike DCN3.1’s explicit disable branch; ODM segment decoding treats segment count `2` as reserved and maps it to `-1`, which is useful for error detection.
