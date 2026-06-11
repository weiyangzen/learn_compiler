# Research: sources/bpf-next/drivers/media/platform/sunxi/sun6i-mipi-csi2/Kconfig

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-mipi-csi2/Kconfig`
Defines `CONFIG_VIDEO_SUN6I_MIPI_CSI2` for the A31/V3/V3s MIPI CSI-2 receiver, depending on Sun6i MIPI D-PHY support plus clocks/reset/PM. It selects media controller, subdev API, firmware-node parsing, generic MIPI D-PHY, and regmap MMIO. Integration role: bridge-only block feeding downstream CSI.
