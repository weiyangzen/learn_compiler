# Research: sources/bpf-next/drivers/media/usb/em28xx/em28xx-v4l.h

Source group: `group-002254-f496231d44ea`
Grouped report: `Docs/researches/groups/group-002254-f496231d44ea_research.md`

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-v4l.h`
- Purpose: tiny interface header that exposes analog streaming/VBI entrypoints shared between video and VBI code.
- Important symbols: `em28xx_start_analog_streaming()`, `em28xx_stop_vbi_streaming()`, and `em28xx_vbi_qops`.
- Dependencies/integration: lets [em28xx-vbi.c](sources/bpf-next/drivers/media/usb/em28xx/em28xx-vbi.c) reuse streaming control implemented in [em28xx-video.c](sources/bpf-next/drivers/media/usb/em28xx/em28xx-video.c).
- Risks/study notes: minimal surface area, but it also shows that VBI is not independently streamed; it is a queue/view over the analog capture path owned by the video module.
