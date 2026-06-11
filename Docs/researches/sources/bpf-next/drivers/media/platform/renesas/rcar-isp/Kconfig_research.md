# Research: sources/bpf-next/drivers/media/platform/renesas/rcar-isp/Kconfig

Source group: `group-002202-7d4f2e6b5ce8`
Grouped report: `Docs/researches/groups/group-002202-7d4f2e6b5ce8_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rcar-isp/Kconfig`
- Purpose: build-time option for the R-Car ISP channel-selector subdriver.
- Important configuration: `CONFIG_VIDEO_RCAR_ISP` is tristate, depends on platform V4L2/media-controller support and OF, and selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `RESET_CONTROLLER`, and `V4L2_FWNODE`.
- Integration role: enables module `rcar-isp`, which provides the ISP subdevice used by Gen4 VIN/CSI pipelines.
- Risks: no hidden logic here; the key point is that the ISP is modeled as a V4L2 subdevice, not a capture node.
- Study notes: pair this with the Makefile and `csisp.c`; the Kconfig dependencies tell you the expected kernel subsystems involved.
