# Research: sources/bpf-next/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/Makefile

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/Makefile`
Builds the composite `sun8i-a83t-mipi-csi2.o` from `sun8i_a83t_mipi_csi2.o` and `sun8i_a83t_dphy.o`. The split separates PHY-provider behavior from CSI-2 controller/subdev logic. Study note: this is the main structural difference from the Sun6i MIPI receiver.
