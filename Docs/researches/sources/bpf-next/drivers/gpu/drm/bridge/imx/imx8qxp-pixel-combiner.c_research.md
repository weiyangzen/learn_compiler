# Research: sources/bpf-next/drivers/gpu/drm/bridge/imx/imx8qxp-pixel-combiner.c

Source group: `group-001616-178be53bb437`
Grouped report: `Docs/researches/groups/group-001616-178be53bb437_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/imx/imx8qxp-pixel-combiner.c`
Provides a simple DRM bridge for the i.MX8QM/QXP pixel combiner block. In this implementation it mostly configures per-stream polarity/data-format state and leaves the hardware in bypass mode, acting as a format/polarity adapter between upstream display blocks and the next bridge.

Important symbols and configuration: `struct imx8qxp_pc` holds MMIO base, APB clock, and two channel bridges; `struct imx8qxp_pc_channel` tags each bridge with `stream_id`. Register helpers `imx8qxp_pc_read/write/_set/_clr` wrap the block’s set/clear register convention. `imx8qxp_pc_bridge_mode_set()` performs runtime PM, enables APB clock, sets active-low HSYNC/VSYNC, active-high DVALID, masks first-frame output, selects RGB pixel format for stream 0 or 1, and sets `PC_DISP_BYPASS()`. Bus-format conversion is narrow: `RGB888_1X30_CPADLO -> RGB888_1X36_CPADLO` and `RGB666_1X30_CPADLO -> RGB666_1X36_CPADLO`.

Dependencies and integration: uses device-tree child nodes as per-stream bridge instances, each linked to a downstream bridge through graph port 1. Runtime PM suspend/resume resets or releases the combiner by toggling `PC_FULL_RESET_N` under the APB clock. Mode validation only checks `hdisplay <= 2560`.

Risks and study notes: despite the “combiner” name, the code explicitly supports bypass only, so feature coverage is intentionally limited. Probe cleanup only removes channel 0 in one failure path when channel 1 setup failed, which is sufficient for the current two-channel loop but worth checking if the structure evolves. `mode_set()` logs clock/PM enable failures yet continues writing registers.
