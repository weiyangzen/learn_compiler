# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_lvds.c

Source group: `group-001802-4fbb8c106b7d`
Grouped report: `Docs/researches/groups/group-001802-4fbb8c106b7d_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_lvds.c`
- Implements the Rockchip LVDS output block as a DRM component/encoder/bridge wrapper, with separate RK3288 and PX30 probe/power/configuration paths and bridge/panel discovery via OF graph.
- Important symbols are `struct rockchip_lvds`, `struct rockchip_lvds_soc_data`, `rockchip_lvds_encoder_atomic_check()`, SoC-specific `*_poweron`, `*_grf_config`, `*_set_vop_source`, encoder helper tables, and `rockchip_lvds_bind()/unbind()`.
- Depends on GRF syscon/regmap, runtime PM, clocks/PHY/pinctrl, DRM bridge/panel/of helpers, and `rockchip_encoder`. Risks/study notes: atomic check always sets `output_type = DRM_MODE_CONNECTOR_LVDS` even for RGB mode; enable error paths unprepare the panel but do not clearly undo prior power-on/config side effects; bind logic derives output/format from DT strings and remote bridge/panel properties.
