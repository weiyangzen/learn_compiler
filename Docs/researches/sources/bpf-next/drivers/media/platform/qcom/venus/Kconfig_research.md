# Research: sources/bpf-next/drivers/media/platform/qcom/venus/Kconfig

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/Kconfig`
- Purpose: build-time enablement for the Qualcomm Venus V4L2 mem2mem encoder/decoder driver.
- Important symbols/configuration: `CONFIG_VIDEO_QCOM_VENUS` is `tristate`, depends on V4L2 mem2mem, Qualcomm SMEM, `VIDEO_DEV`, ARM64/IOMMU on Qualcomm or `COMPILE_TEST`, and selects `QCOM_MDT_LOADER`, `QCOM_SCM`, `VIDEOBUF2_DMA_CONTIG`, `V4L2_MEM2MEM_DEV`.
- Dependencies/integration: expresses that the driver needs firmware loading, secure monitor hooks, and contiguous DMA-backed vb2 queues.
- Risks/study notes: selected options show the driver’s hard runtime assumptions; the ARM64/IOMMU dependency is a useful signal that firmware and buffer mapping paths are not generic.
