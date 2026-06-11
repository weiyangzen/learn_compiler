# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-video-v4l.c

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-video-v4l.c`
- Purpose: chip-level routing adapter for the SAA7115 video decoder subdevice.
- Important symbols: `routing_scheme{0,1}` map pvrusb2 logical inputs to `SAA7115_*` routes; `pvr2_saa7115_subdev_update()` selects the route when `input_dirty` or `force_dirty` is set.
- Dependencies: `pvrusb2-hdw-internal.h`, `media/i2c/saa7115.h`, and subdev `sd->ops->video->s_routing`.
- Integration role: internal glue between pvrusb2 input state and the external decoder’s V4L2 subdevice API.
- Risks: direct call through `sd->ops->video->s_routing` assumes those ops exist; invalid routing scheme/input only logs and returns.
- Study notes: behavior varies by `hdw_desc->signal_routing_scheme`, so board descriptor contents are critical.
