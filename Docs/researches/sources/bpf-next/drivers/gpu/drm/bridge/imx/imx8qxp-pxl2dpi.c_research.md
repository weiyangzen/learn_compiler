# Research: sources/bpf-next/drivers/gpu/drm/bridge/imx/imx8qxp-pxl2dpi.c

Source group: `group-001616-178be53bb437`
Grouped report: `Docs/researches/groups/group-001616-178be53bb437_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/imx/imx8qxp-pxl2dpi.c`
Implements the i.MX8QXP pixel-link-to-DPI bridge. It converts the pixel-link side bus format to parallel RGB output, selects which pixel link feeds the block through SCU control, and can mirror configuration into a companion PXL2DPI for dual-link LVDS pipelines.

Important symbols and configuration: `struct imx8qxp_pxl2dpi` combines `regmap`, SCU handle/resource, cached input/output bus formats, `pl_sel`, and an optional companion bridge. `PXL2DPI_CTRL` values `CFG_24BIT` and `CFG2_18BIT` are the only output mappings programmed. `imx8qxp_pxl2dpi_bridge_atomic_check()` caches negotiated bus formats; `mode_set()` does runtime PM, issues `IMX_SC_C_PXL_LINK_SEL`, writes `PXL2DPI_CTRL` based on output format, and forwards state to the companion if present. Bus-format mapping is fixed from 36-bit padded RGB input to 24-bit or 18-bit DPI output.

Dependencies and integration: uses syscon parent regmap, SCU firmware control, runtime PM, OF graph helpers, and downstream bridge discovery from port 1. `imx8qxp_pxl2dpi_set_pixel_link_sel()` derives `pl_sel` from port 0 endpoint ID. Companion discovery uses `fsl,companion-pxl2dpi` plus `drm_of_lvds_get_dual_link_pixel_order()` on the downstream bridges’ port 1 nodes to detect dual-link topology.

Risks and study notes: format support is intentionally narrow; unsupported output formats only log an error in `mode_set()` after PM has been acquired. The dual-link companion path does not add separate enable logic here; it only mirrors mode and disable callbacks, so full sequencing depends on downstream LDB behavior. `imx8qxp_pxl2dpi_find_next_bridge()` requires exactly one available endpoint on port 1.
