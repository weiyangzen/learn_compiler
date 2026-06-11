# Research: sources/bpf-next/drivers/staging/media/ipu3/Kconfig

Source group: `group-003334-0dc19af80255`
Grouped report: `Docs/researches/groups/group-003334-0dc19af80255_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/Kconfig`
- Purpose: build-time config entry for the Intel IPU3 ImgU staging driver, unrelated to the i.MX code except by repository proximity.
- Important configuration: `config VIDEO_IPU3_IMGU` is `tristate`, depends on `PCI`, `VIDEO_DEV`, and `X86`, and selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `IOMMU_IOVA`, and `VIDEOBUF2_DMA_SG`.
- Integration role: gates compilation of the `ipu3-imgu` module and ensures required media/VB2/IOMMU infrastructure is enabled.
- Risks/study notes: no runtime behavior is visible here; the main thing to track is that this driver is x86- and PCI-only, so it is orthogonal to the ARM/i.MX media stack in this group.
