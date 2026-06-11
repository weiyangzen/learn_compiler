# Research: sources/bpf-next/include/uapi/linux/dvb/video.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/dvb/video.h`
- Deprecated DVB video-decoder UAPI: enums for format/source/state, `video_command` for structured play/stop/freeze control, `video_event`, `video_status`, `video_still_picture`, capability bits, and classic ioctls like `VIDEO_GET_EVENT`, `VIDEO_COMMAND`, `VIDEO_GET_PTS`.
- Integration is legacy MPEG decoder control with both simple and richer command paths; risks are deprecated semantics, embedded userspace pointers (`iFrame`), and the explicitly non-y2038-safe `long timestamp` in `video_event`.
