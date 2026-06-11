# Research: sources/bpf-next/drivers/media/platform/amlogic/c3/isp/Kconfig

Source group: `group-002178-e6c32a8b4adf`
Grouped report: `Docs/researches/groups/group-002178-e6c32a8b4adf_research.md`

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/Kconfig`
- Declares `CONFIG_VIDEO_C3_ISP`, the Amlogic C3 ISP pipeline driver.
- Depends on `ARCH_MESON || COMPILE_TEST`, `VIDEO_DEV`, and `OF`; selects media-controller, subdev API, contiguous/vmalloc VB2 helpers, `V4L2_FWNODE`, and `V4L2_ISP`.
- Help text positions it as a raw-image processing pipeline with memory output.
- Integration role: this is a media-controller style capture pipeline, not a mem2mem encoder.
