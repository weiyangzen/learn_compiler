# Research: sources/bpf-next/drivers/media/pci/intel/ipu3/Kconfig

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu3/Kconfig`
- Purpose: Kconfig for the Intel IPU3 CIO2 CSI-2 receiver driver.
- Important configuration: `CONFIG_VIDEO_IPU3_CIO2` depends on `VIDEO_DEV`, `PCI`, `ACPI || COMPILE_TEST`, `X86`, and tolerates `IPU_BRIDGE` being built or absent; selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `V4L2_FWNODE`, and `VIDEOBUF2_DMA_SG`.
- Integration: this is the consumer-facing IPU3 capture block that can use `IPU_BRIDGE` when firmware graph data is missing.
