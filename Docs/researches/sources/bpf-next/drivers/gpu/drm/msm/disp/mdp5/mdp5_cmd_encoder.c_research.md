# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_cmd_encoder.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_cmd_encoder.c`
- Purpose: Command-mode MDP5 encoder support, centered on pingpong tearcheck setup and START/enable sequencing.
- Important symbols: `pingpong_tearcheck_setup()` programs PP sync/threshold/autorefresh registers from mode timing and `vsync_clk`; `pingpong_tearcheck_enable()/disable()` manage the clock and `REG_MDP5_PP_TEAR_CHECK_EN`; `mdp5_cmd_encoder_enable()/disable()` coordinate CTL encoder state and encoder flush/commit.
- Dependencies/integration: Requires a DSI command-mode interface, the CRTC pipeline/mixer, CTL helpers, and `mdp5_kms->vsync_clk`.
- Risks: comment states tearcheck currently emits at roughly half the desired panel refresh rate as a stability fallback because panel interrupts are not wired up yet; any `vsync_clk` bring-up issue disables command-mode enable entirely.
- Study notes: This file explains why command mode needs PP_DONE completion and explicit START semantics while video mode does not.
