# Research: sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi.h

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi.h`
Declares common Sun6i CSI types and top-level device state. Important symbols: port indices (`PARALLEL`, `MIPI_CSI2`, `ISP`), `sun6i_csi_device` embedding standalone V4L2/media objects plus `bridge` and `capture` substructures, and `sun6i_csi_variant` for fixed mod clock rates. Dependencies: bridge and capture headers. Study note: this header makes the driver composition explicit and shows that capture/bridge share one regmap/clock/reset owner.
