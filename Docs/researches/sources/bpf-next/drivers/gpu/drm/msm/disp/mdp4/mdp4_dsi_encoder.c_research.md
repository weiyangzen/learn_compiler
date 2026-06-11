# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_dsi_encoder.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_dsi_encoder.c`
- Purpose: MDP4 DSI video-mode encoder programming and enable/disable sequencing.
- Important symbols: `mdp4_dsi_encoder_mode_set()` converts DRM timings into DSI register values; `mdp4_dsi_encoder_enable()` configures DMA packing and routes the CRTC to `INTF_DSI_VIDEO`; `disable()` clears enable and waits for primary vsync so disable latches.
- Dependencies/integration: Uses `mdp4_crtc_set_config()` and `mdp4_crtc_set_intf()` plus direct register writes; compiled only under `CONFIG_DRM_MSM_DSI`.
- Risks: only video-mode DSI is implemented here; `dsi_hsync_skew` and panel-dependent polarity details are hard-coded placeholders.
- Study notes: This is a minimal encoder wrapper: it mostly translates mode timings and toggles `REG_MDP4_DSI_ENABLE`.
