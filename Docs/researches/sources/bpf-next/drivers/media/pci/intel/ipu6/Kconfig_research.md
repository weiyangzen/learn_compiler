# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/Kconfig

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/Kconfig`
- Purpose: top-level build option for the Intel IPU6 driver family.
- Important configuration: `CONFIG_VIDEO_INTEL_IPU6` is tristate, depends on `ACPI || COMPILE_TEST`, `VIDEO_DEV`, `X86 && HAS_DMA`, and permissively on `IPU_BRIDGE || !IPU_BRIDGE`; it selects `AUXILIARY_BUS`, `IOMMU_IOVA`, V4L2 subdev/media-controller infrastructure, `VIDEOBUF2_DMA_SG`, and `V4L2_FWNODE`.
- Dependencies: this is the feature gate for both the core IPU6 driver and ISYS module built in the Makefile.
- Integration role: ensures the platform has the bus, DMA/IOMMU, and media framework pieces required by the code below.
- Risks: hard x86/DMA dependency means no generic portability; the `IPU_BRIDGE || !IPU_BRIDGE` dependency is effectively always true and mainly documents optional bridge support.
- Study notes: use this with `Makefile` to understand module split and mandatory subsystem selections.
