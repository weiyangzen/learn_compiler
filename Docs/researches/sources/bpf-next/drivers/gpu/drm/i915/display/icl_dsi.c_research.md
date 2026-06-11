# Research: sources/bpf-next/drivers/gpu/drm/i915/display/icl_dsi.c

Source group: `group-001646-258903585231`
Grouped report: `Docs/researches/groups/group-001646-258903585231_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/icl_dsi.c`
- Purpose: Gen11+ Intel DSI encoder implementation for bring-up, timing/programming, panel command transport, power sequencing, DSC handling, and connector/host registration.
- Important symbols: low-level packet path `dsi_send_pkt_payld()`, `dsi_send_pkt_hdr()`, `gen11_dsi_host_transfer()`; enable/disable pipeline `gen11_dsi_pre_pll_enable()`, `gen11_dsi_pre_enable()`, `gen11_dsi_enable()`, `gen11_dsi_disable()`, `gen11_dsi_post_disable()`; timing helpers `afe_clk()`, `gen11_dsi_set_transcoder_timings()`; config paths `gen11_dsi_compute_config()`, `gen11_dsi_get_config()`; init entry `icl_dsi_init()`.
- Dependencies/config: depends on DRM MIPI DSI helpers, backlight/panel/VBT infrastructure, combo PHY/DDI MMIO, DSC helpers, scaler disable, and Intel encoder/connector abstractions. Platform branches exist for Gen11, TGL/JSL/EHL, ADL-S/P, and display ver 12+.
- Integration role: wires a DSI encoder and connector into DRM, exposes a `mipi_dsi_host`, translates atomic crtc state into transcoder/PHY programming, runs VBT panel sequences, and participates in fastset / sync-state / hw-state discovery.
- Risks: sequencing is strict. Misordering IO power, PLL mapping, lane power-up, ULPS entry/exit, or panel command drain can wedge the link or panel. There are several explicit workarounds (`icl_apply_kvmr_pipe_a_wa()`, `adlp_set_lp_hs_wakeup_gb()`) and mode math special cases for DSC and dual-link.
- Study notes: the file is best understood as phases: packet transport helpers -> PHY/clock programming -> transcoder/timing programming -> power/panel enable sequence -> reverse disable sequence -> compute/get-config -> encoder/connector/host object setup.
