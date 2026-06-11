# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_edp_panel_control.c

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_edp_panel_control.c`
- Purpose: large eDP control module covering panel mode selection, AUX backlight control, ILR optimization checks, power sequencing, PSR setup, Replay setup, ALPM, ASSR, and panel readiness waits.
- Key symbols: `dp_get_panel_mode()` / `dp_set_panel_mode()`, `edp_set_backlight_level_nits()`, `edp_get_backlight_level_nits()`, `edp_set_panel_power()`, `edp_setup_psr()`, `edp_setup_freesync_replay()`, `edp_set_psr_allow_active()`, `edp_set_replay_allow_active()`, `edp_receiver_ready_T7/T9()`, `edp_set_panel_assr()`.
- Dependencies: extremely broad; uses DPCD access, capability helpers, hardware service callbacks (`hwss`), DMUB PSR/Replay services, ABM/panel control, timing/bandwidth helpers, and PSP/DMUB command paths.
- Integration/risk/study notes: this is a policy-heavy integration point between link code and platform firmware/hardware services. Many paths branch on panel capabilities (`panel_luminance_control`, OLED, PSR version, Replay support, DMUB caps), so correctness depends on capability probing done elsewhere. Timing functions model spec-defined T7/T9/T12 waits; AUX backlight and ASSR handling are especially interop-sensitive.
