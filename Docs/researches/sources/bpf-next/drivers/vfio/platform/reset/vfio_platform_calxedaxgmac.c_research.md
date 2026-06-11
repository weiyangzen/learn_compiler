# Research: sources/bpf-next/drivers/vfio/platform/reset/vfio_platform_calxedaxgmac.c

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/platform/reset/vfio_platform_calxedaxgmac.c`
Purpose: deprecated reset helper for Calxeda XGMAC. Key logic is minimal: `vfio_platform_calxedaxgmac_reset()` lazily maps region 0, disables DMA interrupts, and calls `xgmac_mac_disable()` to stop TX/RX and DMA engine activity. Integration is through `module_vfio_reset_handler("calxeda,hb-xgmac", ...)`. Study note: this is a quiesce-style reset rather than a full hardware reinitialization, so callers rely on “safe enough to hand to userspace” rather than full device reprobe semantics.
