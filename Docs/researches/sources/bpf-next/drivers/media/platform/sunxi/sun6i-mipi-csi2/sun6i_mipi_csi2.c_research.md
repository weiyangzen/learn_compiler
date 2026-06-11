# Research: sources/bpf-next/drivers/media/platform/sunxi/sun6i-mipi-csi2/sun6i_mipi_csi2.c

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-mipi-csi2/sun6i_mipi_csi2.c`
Implements the A31-style MIPI CSI-2 bridge subdevice. Important symbols: format table for RAW8/RAW10 Bayer mbus codes, controller `configure/enable/disable`, `s_stream` that gets sensor pixel rate, computes D-PHY timing, configures and powers the PHY, and async notifier/bridge setup for a single upstream sensor. Dependencies: generic PHY MIPI D-PHY helpers, runtime PM, regmap MMIO clocked by `"bus"`, and V4L2 async/media graph. Risks: only VC0 is supported, there is no explicit interrupt/error handling path here, and runtime cleanup calls `phy_exit` though initialization is done on a devm-managed object. Study note: the controller is modeled purely as a subdev bridge with one sink and one source pad.
