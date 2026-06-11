# Research: sources/bpf-next/drivers/media/platform/cadence/Kconfig

Source group: `group-002182-97a4394f1639`
Grouped report: `Docs/researches/groups/group-002182-97a4394f1639_research.md`

## `sources/bpf-next/drivers/media/platform/cadence/Kconfig`
- Declares two tristates: `CONFIG_VIDEO_CADENCE_CSI2RX` and `CONFIG_VIDEO_CADENCE_CSI2TX`.
- RX depends on `VIDEO_DEV` and selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `V4L2_FWNODE`, `GENERIC_PHY`, and `GENERIC_PHY_MIPI_DPHY`.
- TX depends on `VIDEO_DEV` and selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, and `V4L2_FWNODE`.
- Integration role: feature gates for Cadence CSI-2 receiver and transmitter bridge subdevices.
