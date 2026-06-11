# Research: sources/bpf-next/drivers/media/platform/amlogic/c3/mipi-adapter/Kconfig

Source group: `group-002179-dc943e173624`
Grouped report: `Docs/researches/groups/group-002179-dc943e173624_research.md`

## `sources/bpf-next/drivers/media/platform/amlogic/c3/mipi-adapter/Kconfig`
- Purpose: Build-time option for the C3 MIPI adapter bridge driver.
- Important symbols/config: `CONFIG_VIDEO_C3_MIPI_ADAPTER` is tristate, depends on `ARCH_MESON || COMPILE_TEST`, `VIDEO_DEV`, and `OF`, and selects `MEDIA_CONTROLLER`, `V4L2_FWNODE`, and `VIDEO_V4L2_SUBDEV_API`.
- Dependencies/integration: This is the Kconfig hook that makes the adapter subdevice available to the media graph between CSI-2 receiver and ISP.
- Risks/study notes: No extra dependency on CSI-2 support is enforced here; graph completeness is left to DT/media topology.
