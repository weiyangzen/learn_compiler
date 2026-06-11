# Research: sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-csi.c

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-csi.c`
Purpose: internal CSI-2 receiver subdevice for `rkisp1`, covering sensor linking, MIPI receiver/D-PHY configuration, IRQ handling, pad format negotiation, and stream on/off. Important symbols are `rkisp1_csi_link_sensor()`, `rkisp1_csi_config()`, `rkisp1_csi_start()/stop()`, `rkisp1_csi_isr()`, and the subdev pad/video ops.

Dependencies/integration: uses `rkisp1_mbus_info` for dt/bus-width lookup, `phy-mipi-dphy` for lane timing, async-sensor bookkeeping from `rkisp1-dev.c`, and forwards streaming to the remote sensor subdev. Risks/study notes: only CSI-2 DPHY sources are accepted on this path, DPHY errctrl IRQs are dynamically masked/unmasked to avoid interrupt storms, and source format is forced to mirror sink format.
