# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-ioctl.c

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-ioctl.c`
- Purpose: implements V4L2 ioctl operations for format negotiation, input/audio/tuner/standard control, VBI service handling, encoder commands, status reporting, and debug register access.
- Important logic: YUV vs MPEG format negotiation in `*_fmt_vid_cap`; VBI service sanitization/expansion through `select_service_from_set()`, `cx18_expand_service_set()`, and `cx18_get_service_set()`; `cx18_do_s_input()`, `cx18_do_s_frequency()`, and `cx18_do_s_std()` centralize stateful routing/standard changes used by probe and open paths.
- Integration role: `cx18_ioctl_ops` binds user ioctls to stream/VBI/audio/video/tuner/mailbox behavior; `cx18_set_funcs()` installs this ops table on `video_device`s.
- Dependencies: uses V4L2 core, AV subdev VBI ops, stream/fileops helpers, audio/video routing helpers, and the queue-backed IDX stream for `VIDIOC_G_ENC_INDEX`.
- Risks/study notes: `cx18_do_s_input()` compares a board-defined `video_type` against `V4L2_INPUT_TYPE_TUNER`, which only works if those constants align semantically in current tables; VBI service prioritization is policy encoded in this file, not queried from hardware; encoder pause/resume depends on locating a valid active firmware task handle.
