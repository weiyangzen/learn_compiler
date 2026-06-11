# Research: sources/bpf-next/drivers/gpu/drm/rockchip/Kconfig

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/Kconfig`
- Purpose: Kconfig entry point for Rockchip DRM and its output/bridge subdrivers.
- Important configuration: `DRM_ROCKCHIP` selects core DRM helpers and conditionally selects bridge stacks such as Analogix DP, DW HDMI, DW HDMI QP, DW MIPI DSI/DSI2, Innosilicon HDMI, and audio codec support for CDN DP.
- Integration role: defines which source files become reachable and which helper subsystems are guaranteed available when specific Rockchip display blocks are enabled.
- Dependencies: `DRM`, `ARCH_ROCKCHIP || COMPILE_TEST`, `OF`, optional `ROCKCHIP_IOMMU`, plus feature-specific prerequisites like `PINCTRL`, `EXTCON`, or `SND_SOC`.
- Risks: feature enablement is highly cross-coupled; wrong combinations can exclude bridge code or audio support even if the core driver is built.
- Study notes: `ROCKCHIP_VOP` and `ROCKCHIP_VOP2` are the central display-engine switches; most encoder/bridge options are thin SoC glue around common DRM bridge IP.
