# Research: sources/bpf-next/drivers/media/platform/qcom/camss/Kconfig

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/Kconfig`
Purpose: Build option for the Qualcomm CAMSS driver.

Important symbols/configuration: `VIDEO_QCOM_CAMSS` is tristate, depends on `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, and `(ARCH_QCOM && IOMMU_DMA) || COMPILE_TEST`, and selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `VIDEOBUF2_DMA_SG`, and `V4L2_FWNODE`.

Dependencies/integration: Encodes core subsystem requirements for the camera graph and scatter-gather vb2 backend.

Risks: `COMPILE_TEST` allows non-QCOM builds, so code must remain portable at compile time.

Study notes: The selects explain why the driver stack assumes MC/subdev APIs and SG-backed video buffers.
