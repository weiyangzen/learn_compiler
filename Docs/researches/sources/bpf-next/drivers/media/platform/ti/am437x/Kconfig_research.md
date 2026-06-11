# Research: sources/bpf-next/drivers/media/platform/ti/am437x/Kconfig

Source group: `group-002218-53ab060c0199`
Grouped report: `Docs/researches/groups/group-002218-53ab060c0199_research.md`

## `sources/bpf-next/drivers/media/platform/ti/am437x/Kconfig`
Defines `VIDEO_AM437X_VPFE`, the TI AM437x VPFE capture driver, with media-controller, V4L2 subdev API, VB2 DMA-contig, and fwnode parsing support. Dependency set is narrow and platform-specific (`SOC_AM43XX || COMPILE_TEST`). Integration role: this is a classic capture-node driver, not a pure bridge/subdevice.
