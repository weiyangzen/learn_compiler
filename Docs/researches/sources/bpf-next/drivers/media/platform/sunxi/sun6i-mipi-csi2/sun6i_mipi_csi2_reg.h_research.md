# Research: sources/bpf-next/drivers/media/platform/sunxi/sun6i-mipi-csi2/sun6i_mipi_csi2_reg.h

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-mipi-csi2/sun6i_mipi_csi2_reg.h`
Register definitions for the Sun6i MIPI CSI-2 receiver, including control/config, virtual-channel/data-type routing, interrupt enable/pending bits, and per-channel register spacing. Integration role: hardware ABI for controller setup in `sun6i_mipi_csi2.c`. Study note: many interrupt/status definitions are present but not actively used in the visible driver logic.
