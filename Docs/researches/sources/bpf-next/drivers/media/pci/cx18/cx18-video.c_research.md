# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-video.c

Source group: `group-002159-5a9141f4f708`
Grouped report: `Docs/researches/groups/group-002159-5a9141f4f708_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-video.c`
- Purpose: applies the currently selected cx18 video input routing to the A/V subdevice.
- Important symbols: `cx18_video_set_io()` reads `cx->active_input` and calls `v4l2_subdev_call(..., video, s_routing, ...)` with the board-specific input map.
- Dependencies: depends on `cx->card->video_inputs[]`, `cx->sd_av`, and V4L2 subdevice routing support.
- Integration role: thin adapter from cx18 board/input state to subdevice hardware mux programming.
- Risks: assumes `active_input` indexes a valid board input entry and that the subdevice accepts the routing tuple.
- Study notes: all actual routing policy lives in card configuration, not here.
