# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_mixer.c

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_mixer.c`
Purpose: DE2/DE3/DE33 mixer/engine driver, providing DRM plane format mapping, plane routing/blending commit, mode-size/interlace programming, component bind, DMA constraints, and SoC-specific mixer configuration tables. Important symbols are `de2_formats[]`, `sun8i_mixer_drm_format_to_hw()`, `sun8i_mixer_commit()`, `sun8i_layers_init()`, `sun8i_mixer_init()`, and `sun8i_mixer_cfg`.
Dependencies/integration: this is the display-engine side consumed by TCON/CRTC code and by UI/VI layer implementations; it maintains the engine list used for DT graph matching. Risks/study notes: the block is limited to 32-bit DMA addresses, several SoCs require hardcoded module clock rates, DE33 splits control across `top` and `display` regmaps with channel remapping, and full register-space zeroing is used as reset strategy on DE2/DE3.
