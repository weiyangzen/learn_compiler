# Research: sources/bpf-next/drivers/gpu/drm/bridge/imx/imx8qxp-ldb.c

Source group: `group-001616-178be53bb437`
Grouped report: `Docs/researches/groups/group-001616-178be53bb437_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/imx/imx8qxp-ldb.c`
Implements the i.MX8QXP LVDS Display Bridge as a DRM bridge layered on shared `ldb`/`ldb_channel` helpers from `imx-ldb-helper.h`. The driver owns one active channel locally, can discover a companion LDB for dual-link LVDS, and programs PHY, clocks, bus formats, sync polarity, and LDB control bits during atomic mode setup.

Important symbols and configuration: `struct imx8qxp_ldb` wraps clocks, companion bridge, and active channel selection; `struct imx8qxp_ldb_channel` adds LVDS PHY and `di_id`. `imx8qxp_ldb_set_phy_cfg()` derives LVDS PHY options, including split-link slave/master behavior. `imx8qxp_ldb_bridge_mode_set()` is the core sequencing point: runtime PM, `phy_init/set_mode/configure`, pixel/bypass clock rates, `LDB_CH_SEL`, VSYNC polarity bits, helper mode programming, and `SS_CTRL` HSYNC/VSYNC polarity bits. Bus-format negotiation is explicit via `imx8qxp_ldb_bus_output_fmts[]` and the atomic bus-fmt callbacks. Mode validation caps clock at 170 MHz overall and 150 MHz for single-link.

Dependencies and integration: relies on DRM bridge atomic helpers, generic PHY LVDS validation/configuration, runtime PM, `regmap`, device-tree graph parsing, and internal LDB helper routines for attach/init/next-bridge/add/remove. DT properties matter for `lvds_phy`, graph endpoints, and optional `fsl,companion-ldb`. Companion discovery also uses `drm_of_lvds_get_dual_link_pixel_order()` to align channel numbering with odd/even pixel ordering.

Risks and study notes: error handling is often log-and-continue in `mode_set`/enable paths after `pm_runtime_get_sync()`, `phy_init()`, `phy_set_mode()`, `phy_configure()`, and clock rate calls, so partial hardware programming is possible. The probe enforces exactly one local available channel; multi-channel availability is treated as invalid for this driver shape. Dual-link recursion into companion bridge callbacks assumes compatible lifecycle ordering and that the companion bridge functions are present.
