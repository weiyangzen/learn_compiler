# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_rgb.c

Source group: `group-001802-4fbb8c106b7d`
Grouped report: `Docs/researches/groups/group-001802-4fbb8c106b7d_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_rgb.c`
- Small helper for internal RGB-style outputs: discovers panel/bridge endpoints, creates a simple DRM encoder plus bridge connector, and maps connector bus format to Rockchip CRTC output mode in `rockchip_rgb_encoder_atomic_check()`.
- Important symbols are `struct rockchip_rgb`, `rockchip_rgb_init()`, `rockchip_rgb_fini()`, and `rockchip_rgb_encoder_helper_funcs`; endpoint filtering uses `rockchip_drm_endpoint_is_subdriver()` to skip subordinate pipeline nodes.
- Depends on DRM bridge/panel/of helpers and `rockchip_encoder`. Risks/study notes: the atomic check sets `output_type = DRM_MODE_CONNECTOR_LVDS`, so “RGB” here is modeled through LVDS-style connector typing; `rockchip_rgb_init()` returns `NULL` when no endpoint exists but `ERR_PTR()` on lookup/init failures, so callers must distinguish the two.
