# Research: sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/Kconfig

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/Kconfig`
Defines `CONFIG_VIDEO_SUN6I_CSI` for newer Allwinner CSI hardware, as module support for A31/A83T/H3/V3/V3s/A64-style CSI. Dependencies add runtime PM and `REGMAP_MMIO`, and selected features are media controller, subdev API, vb2 DMA-contig, and firmware-node parsing. Integration role: enables the more modular bridge/capture split used by the Sun6i driver family.
