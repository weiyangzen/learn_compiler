# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-routing.c

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-routing.c`
- Purpose: configure audio and video routing across board-specific muxers, decoders, GPIO logic, and video processing chips.
- Important symbols: `ivtv_audio_set_io`, `ivtv_video_set_io`.
- Dependencies: card descriptors (`itv->card`), subdev routing operations, and optional hardware blocks `M52790`, `MSP34XX`, `UPD64031A`, `UPD6408X`, GPIO.
- Integration role: applies the selected logical input/output from ioctl paths to the actual board wiring.
- Risks: board-specific routing is table-driven and hardware-conditional; wrong card metadata would misroute signals without protection here.
- Study notes: this file is small but important when tracing `VIDIOC_S_INPUT`, radio mode, and capture initialization behavior.
