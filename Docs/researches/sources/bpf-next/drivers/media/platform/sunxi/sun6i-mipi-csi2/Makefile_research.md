# Research: sources/bpf-next/drivers/media/platform/sunxi/sun6i-mipi-csi2/Makefile

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-mipi-csi2/Makefile`
Builds `sun6i-mipi-csi2.o` from `sun6i_mipi_csi2.o` under `CONFIG_VIDEO_SUN6I_MIPI_CSI2`. Single-file implementation means probe, bridge logic, PM, and streaming control all live together. Study note: unlike A83T, D-PHY is external and not built here.
