# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_fb.h

Source group: `group-001802-4fbb8c106b7d`
Grouped report: `Docs/researches/groups/group-001802-4fbb8c106b7d_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_fb.h`
- Minimal public header exporting `rockchip_drm_mode_config_init(struct drm_device *dev)`.
- Acts as the narrow interface from display pipeline drivers into framebuffer/mode-config setup.
- Study note: no local types or policy live here; all behavior is in `rockchip_drm_fb.c`.
