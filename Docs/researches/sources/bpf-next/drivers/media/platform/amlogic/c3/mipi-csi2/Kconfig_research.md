# Research: sources/bpf-next/drivers/media/platform/amlogic/c3/mipi-csi2/Kconfig

Source group: `group-002179-dc943e173624`
Grouped report: `Docs/researches/groups/group-002179-dc943e173624_research.md`

## `sources/bpf-next/drivers/media/platform/amlogic/c3/mipi-csi2/Kconfig`
- Purpose: Build-time option for the C3 MIPI CSI-2 receiver driver.
- Important symbols/config: `CONFIG_VIDEO_C3_MIPI_CSI2` is tristate with the same Meson/OF/V4L2 subdevice dependencies and selects as the adapter driver.
- Dependencies/integration: Enables the CSI-2 receiver subdevice at the sensor-facing edge of the media graph.
- Risks/study notes: As with the adapter Kconfig, topology compatibility is not expressed here and must come from DT and runtime graph binding.
