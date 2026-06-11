# Research: sources/bpf-next/drivers/media/platform/synopsys/dw-mipi-csi2rx.c

Source group: `group-002218-53ab060c0199`
Grouped report: `Docs/researches/groups/group-002218-53ab060c0199_research.md`

## `sources/bpf-next/drivers/media/platform/synopsys/dw-mipi-csi2rx.c`
Generic V4L2 subdevice bridge for Synopsys DesignWare MIPI CSI-2 RX, with SoC-specific `drvdata` for RK3568 and i.MX93 register layouts and reset/IPI hooks. Key pieces are `dw_mipi_csi2rx_device`, the register indirection helpers, the format table, async notifier setup from firmware endpoints, and stream start/stop paths that derive PHY timing from `V4L2_CID_LINK_FREQ` and power/manage the external PHY. It integrates as a two-pad media entity that mirrors sink/source formats and forwards frame descriptors and stream enable/disable to the upstream source. Main risk visible here: `imx93_csi2rx_dphy_ipi_enable()` programs `csi2->formats->csi_dt`, which is the first entry of the static format table, not the currently selected active format, so IPI datatype selection looks wrong for most formats; C-PHY is also explicitly unsupported.
