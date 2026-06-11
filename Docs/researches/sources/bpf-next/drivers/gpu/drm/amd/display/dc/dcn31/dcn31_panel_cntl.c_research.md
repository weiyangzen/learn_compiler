# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_panel_cntl.c

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_panel_cntl.c`
- Purpose: DCN31 panel control routed through DMUB commands instead of direct PWM register programming.
- Important symbols: `dcn31_query_backlight_info()` sends `DMUB_CMD__PANEL_CNTL_QUERY_BACKLIGHT_INFO`. `dcn31_panel_cntl_hw_init()` sends `DMUB_CMD__PANEL_CNTL_HW_INIT`, updates cached register fields from the reply, and optionally sends `DMUB_CMD__PANEL_DEBUG_PWM_FREQ` when `debug.pwm_freq` is within `[200, 6250]`. `dcn31_panel_cntl_construct()` maps `pwrseq_inst` either from DIG engine (`support_edp0_on_dp1`) or panel instance.
- Dependencies/integration: Depends on `dc_dmub_srv`, `union dmub_rb_cmd`, panel base callbacks, debug config, and resource pool reference clocks.
- Risks/study notes: Behavior collapses to failure/zero if DMUB is absent or commands fail. `BL_PWM_CNTL2` is explicitly treated as unused. Power-sequencer mapping only handles `ENGINE_ID_DIGA`/`DIGB`; other engines warn and assert.
