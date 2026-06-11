# Research: sources/bpf-next/drivers/gpu/drm/rockchip/dw_dp-rockchip.c

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/dw_dp-rockchip.c`
- Purpose: Rockchip component glue for Synopsys DesignWare DP transmit controller.
- Important symbols: `struct rockchip_dw_dp`, `dw_dp_encoder_atomic_check()`, `dw_dp_rockchip_bind()`, per-SoC `dw_dp_plat_data` for RK3588/RK3576.
- Integration role: creates a DRM encoder, binds the generic `dw_dp` core, and exposes a bridge connector; Rockchip-specific work is mostly output-mode derivation from bridge bus format and endpoint wiring.
- Dependencies: `dw_dp` bridge core, DRM bridge connector helpers, Rockchip encoder helpers, media-bus format definitions.
- Notable behavior: `atomic_check` maps bridge input bus formats into Rockchip VOP output modes such as YUV420, serialized YUV422, or default `ROCKCHIP_OUT_MODE_AAAA`.
- Risks: relies on `drm_atomic_get_new_bridge_state()` and `input_bus_cfg.format` being populated by the upstream bridge chain; if not, mode selection falls through to default behavior.
- Study notes: this is one of the cleanest examples of Rockchip’s pattern: minimal platform wrapper around a shared Synopsys core.
