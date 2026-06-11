# Research: sources/bpf-next/drivers/staging/media/ipu7/Kconfig

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/Kconfig`
- Purpose: build-time feature gate for the IPU7 staging driver.
- Important symbols/configuration: `CONFIG_VIDEO_INTEL_IPU7`, dependencies on `VIDEO_DEV`, `X86`, `HAS_DMA`, `PCI`, and selections for `AUXILIARY_BUS`, `IOMMU_IOVA`, `VIDEO_V4L2_SUBDEV_API`, `MEDIA_CONTROLLER`, `VIDEOBUF2_DMA_SG`, `V4L2_FWNODE`.
- Integration role: enables two modules (`intel_ipu7`, `intel_ipu7_isys`) under one config switch.
- Risks: the tautological `depends on IPU_BRIDGE || !IPU_BRIDGE` effectively neutralizes that dependency; this is likely intentional compatibility glue but is worth noticing.
- Study notes: this confirms the driver is media-controller based and expects DMA/IOMMU support.
