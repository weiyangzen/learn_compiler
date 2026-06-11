# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-video-v4l.h

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-video-v4l.h`
- Purpose: internal header for SAA7115 routing integration.
- Important symbols: declaration of `pvr2_saa7115_subdev_update()`.
- Dependencies: includes `pvrusb2-hdw-internal.h`.
- Integration role: exposes the chip-update hook to the rest of the pvrusb2 hardware layer.
- Risks/study notes: intentionally internal; comments make clear higher layers should use `pvrusb2-hdw.h` instead.
