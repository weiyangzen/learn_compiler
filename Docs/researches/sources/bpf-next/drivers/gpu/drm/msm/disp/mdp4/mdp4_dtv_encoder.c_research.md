# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_dtv_encoder.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_dtv_encoder.c`
- Purpose: MDP4 DTV/HDMI-style encoder handling for external timing generation and clock control.
- Important symbols: `struct mdp4_dtv_encoder` stores `hdmi_clk`, `mdp_clk`, and pixel clock; `mode_set()` computes DTV timing registers; `enable()` sets DMA config, routes to `INTF_LCDC_DTV`, programs/starts clocks, then enables timing engine; `mdp4_dtv_round_pixclk()` exposes clock rounding.
- Dependencies/integration: Depends on two clocks from DT/device, CRTC helpers for routing/config, and external HDMI modeset init in `mdp4_kms.c`.
- Risks: enable path logs clock failures but still proceeds, which can leave partially enabled state; `bsc` exists in the struct but is unused in visible code.
- Study notes: Unlike the DSI encoder, this block actively owns clock rate selection and gate control.
