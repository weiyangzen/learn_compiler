# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_fb.c

Source group: `group-001802-4fbb8c106b7d`
Grouped report: `Docs/researches/groups/group-001802-4fbb8c106b7d_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_fb.c`
- Provides framebuffer creation and DRM mode-config initialization for the Rockchip driver; `rockchip_fb_create()` wraps GEM framebuffer init and optionally adds AFBC metadata with `drm_gem_fb_afbc_init()`.
- Important hooks are `rockchip_drm_fb_funcs`, `rockchip_mode_config_helpers`, and `rockchip_drm_mode_config_funcs`; `rockchip_drm_mode_config_init()` sets default bounds to `4096x4096`, installs atomic helpers, and enables normalized zpos.
- Depends on DRM framebuffer/GEM/atomic helper layers and the GEM object implementation. Risk/study note: AFBC handling is conditional on `modifier[0]`; max dimensions are generic defaults here, so later drivers like VOP2 may tighten mode-config limits.
