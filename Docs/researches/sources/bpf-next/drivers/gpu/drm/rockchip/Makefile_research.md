# Research: sources/bpf-next/drivers/gpu/drm/rockchip/Makefile

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/Makefile`
- Purpose: build composition for the Rockchip DRM driver and all optional subdrivers.
- Important symbols/configuration: `rockchipdrm-y` core objects, and per-config additions such as `rockchip_drm_vop2.o`, `analogix_dp-rockchip.o`, `cdn-dp-core.o`, `dw_hdmi-rockchip.o`, `dw-mipi-dsi-rockchip.o`, `dw-mipi-dsi2-rockchip.o`.
- Integration role: mirrors `Kconfig` feature flags into concrete object inclusion; this is the build-time topology for the Rockchip display stack.
- Dependencies: relies on `CONFIG_DRM_ROCKCHIP` plus the feature booleans from `Kconfig`.
- Risk/study note: object naming makes the split clear: most files are SoC glue for shared bridge/controller IP, while `rockchip_drm_drv.o`, `rockchip_drm_fb.o`, and `rockchip_drm_gem.o` are the real core.
