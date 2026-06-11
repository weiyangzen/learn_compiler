# Research: sources/bpf-next/drivers/media/platform/sunxi/sun4i-csi/sun4i_csi.c

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun4i-csi/sun4i_csi.c`
Core platform driver for the Sun4i CSI bridge/capture block. Important symbols: `sun4i_csi_traits` differentiates SoC variants, async notifier callbacks bind upstream subdevs and create immutable media links, `sun4i_csi_probe` acquires MMIO/IRQ/clocks/reset and initializes both a local bridge subdev and a sink video entity, and runtime PM toggles clocks/reset plus writes `CSI_EN_REG`. Dependencies: platform bus, OF match data, V4L2 async/media graph, `sun4i_csi_dma_register`, and `sun4i_csi_v4l2_register`. Risks: runtime PM resume unconditionally touches `isp_clk` even though `has_isp` can be false, and `sun4i_csi_video_link_validate` is stubbed with `dev_warn_once`, so graph validation is weak. Study note: driver structure is “local bridge subdev + video node + upstream sensor subdev”.
