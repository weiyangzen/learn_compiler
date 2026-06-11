# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-routing.h

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-routing.h`
- Purpose: declarations for audio/video routing helpers.
- Important symbols: `ivtv_audio_set_io`, `ivtv_video_set_io`.
- Dependencies: `struct ivtv`.
- Integration role: shared interface used by ioctl and stream setup code when changing active source paths.
- Risks: none in the header itself.
- Study notes: acts as the glue between V4L2 input state and board-specific hardware routing.
