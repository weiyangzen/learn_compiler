# Research: sources/bpf-next/drivers/gpu/drm/bridge/imx/imx8qm-ldb.c

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/imx/imx8qm-ldb.c`
- Purpose: i.MX8QM-specific LVDS Display Bridge/pixel-mapper driver built on the LDB helper layer plus LVDS PHY programming.
- Important symbols/config: per-channel wrapper `imx8qm_ldb_channel` adds PHY; atomic check validates LVDS PHY settings for single or split link; mode set configures clocks, PHY, sync polarity bits in `SS_CTRL`, and shared LDB control bits; enable/disable powers PHYs and clocks around helper-based register writes.
- Dependencies/integration: helper library, generic PHY LVDS mode/configure/validate APIs, runtime PM, two clocks (`pixel`, `bypass`), OF dual-link pixel-order parsing, next-bridge discovery.
- Risks/study notes: only `DRM_LVDS_DUAL_LINK_ODD_EVEN_PIXELS` is accepted; runtime PM is acquired in `mode_set` rather than enable, so call ordering matters; control-state accumulation across mode sets means reset paths must keep `ldb_ctrl` sane.
