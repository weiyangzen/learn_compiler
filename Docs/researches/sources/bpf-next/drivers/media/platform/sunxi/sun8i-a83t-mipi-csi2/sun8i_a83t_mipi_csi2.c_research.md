# Research: sources/bpf-next/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/sun8i_a83t_mipi_csi2.c

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/sun8i_a83t_mipi_csi2.c`
Implements the A83T CSI-2 bridge/controller subdevice. Important symbols: RAW8/RAW10 Bayer format table, `sun8i_a83t_mipi_csi2_init` applying multiple BSP-derived magic initial values including reserved “hardware lock” registers, controller `configure/enable/disable`, `s_stream` with pixel-rate-driven D-PHY configuration, notifier-based sensor binding, and PM enabling `mod`, `mipi`, and `misc` clocks before reinitialization. Dependencies: internal D-PHY provider, regmap MMIO, runtime PM, V4L2 async/media graph. Risks: heavy reliance on undocumented magic values, only VC0 is used, and cleanup calls `phy_exit` even though the PHY is locally created rather than explicitly initialized here. Study note: this driver is very close to the Sun6i MIPI receiver logically, but hardware bring-up is more stateful and opaque.
