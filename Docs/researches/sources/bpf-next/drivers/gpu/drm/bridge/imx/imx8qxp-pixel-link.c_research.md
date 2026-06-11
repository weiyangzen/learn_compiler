# Research: sources/bpf-next/drivers/gpu/drm/bridge/imx/imx8qxp-pixel-link.c

Source group: `group-001616-178be53bb437`
Grouped report: `Docs/researches/groups/group-001616-178be53bb437_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/imx/imx8qxp-pixel-link.c`
Implements the i.MX8QXP/QM display pixel-link bridge, which is mostly a control-plane bridge between DRM and NXP SCU firmware. It selects the pixel-link master address based on DT routing and toggles SCU controls for enable/valid/sync around bridge enable/disable.

Important symbols and configuration: `struct imx8qxp_pixel_link` stores SCU IPC handle, display controller IDs, sink resource, control selectors, and chosen master address. The small helpers `imx8qxp_pixel_link_enable_*`, `disable_*`, and `set_mst_addr()` all call `imx_sc_misc_set_control()`. `imx8qxp_pixel_link_find_next_bridge()` scans output ports 1..4, chooses a downstream bridge, and prefers a remote endpoint marked with `fsl,companion-pxl2dpi`; the chosen port determines `mst_addr = port_id - 1`. Bus-format negotiation is identity for `RGB888_1X36_CPADLO` and `RGB666_1X36_CPADLO`.

Dependencies and integration: depends on i.MX SCU firmware services (`imx_scu_get_handle`, `imx_sc_misc_set_control`), DRM bridge helpers, and OF graph traversal. Probe reads `fsl,dc-id` and `fsl,dc-stream-id`, maps those to `IMX_SC_C_PXL_LINK_MST{1,2}_*` and `IMX_SC_C_SYNC_CTRL{0,1}`, disables all controls to POR defaults, resolves the next bridge, then registers itself.

Risks and study notes: there is no runtime PM or local data-path programming here; success depends on SCU accepting control writes. Bridge selection logic is topology-sensitive and quietly prefers companion PXL2DPI endpoints when present, so DT endpoint tagging directly changes routing. Error paths defer probing if the downstream bridge is missing.
