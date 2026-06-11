# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dmub_abm.c

Source group: `group-001392-ec595458a84a`
Grouped report: `Docs/researches/groups/group-001392-ec595458a84a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dmub_abm.c`
Purpose: provides the higher-level DMUB-backed ABM wrapper that filters ABM operations to supported eDP/LCD panels and installs the public `abm_funcs`. Key symbols are `abm_feature_support`, the `*_ex` wrappers for init/get/set/pause/save-restore/pipe/backlight operations, `abm_funcs`, and `dmub_abm_create/destroy`. Dependencies are the generic `abm` and `dce_abm` types, `dc_get_edp_links`, DMUB ABM LCD helpers in `dmub_abm_lcd.c`, and `dc_allow_idle_optimizations` around backlight reads. Integration role: this file is an adapter layer that decides “is this panel eligible?” and forwards to LCD-specific DMUB command emitters only when DMCUB support exists. Risks/study notes: support detection is index-based over current eDP enumeration, so `panel_inst` semantics depend on link ordering; many wrappers return success even when they no-op for unsupported panels; and OLED/non-LCD support is explicitly absent.
