# Research: sources/bpf-next/drivers/gpu/drm/rockchip/analogix_dp-rockchip.c

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/analogix_dp-rockchip.c`
- Purpose: Rockchip-specific glue for the Analogix eDP/DP controller, handling clocks, resets, GRF routing, encoder registration, and panel/bridge discovery.
- Important symbols: `struct rockchip_dp_device`, `rockchip_dp_poweron()/powerdown()`, `rockchip_dp_get_modes()`, encoder helper callbacks, `rockchip_dp_link_panel()`, `rockchip_dp_probe()`, `rockchip_dp_bind()`.
- Integration role: wraps `analogix_dp_*` core APIs with Rockchip device-tree parsing and GRF programming so the common Analogix driver can sit in the Rockchip component framework.
- Dependencies: DRM encoder/panel/of helpers, `analogix_dp` bridge core, syscon/regmap, reset/clock APIs, Rockchip encoder helpers from `rockchip_drm_drv.h`.
- Notable behavior: forces RGB output in `rockchip_dp_get_modes()` because the VOP cannot correctly source YUV for eDP; `atomic_check` hardcodes `ROCKCHIP_OUT_MODE_AAAA` and connector type `eDP`.
- Risks: GRF clock enable path in `atomic_enable` has an early return after `drm_of_encoder_active_endpoint()` failure, so cleanup is easy to misreason about; chip matching depends on MMIO base address matching the right entry in the per-compatible table.
- Study notes: the per-SoC `rockchip_dp_chip_data` table is the key abstraction; most of the driver is component/bridge orchestration around that.
