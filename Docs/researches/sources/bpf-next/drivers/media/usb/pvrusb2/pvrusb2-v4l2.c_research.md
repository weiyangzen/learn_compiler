# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-v4l2.c

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-v4l2.c`
- Purpose: primary V4L2 userspace bridge for `pvrusb2`, exposing video/radio device nodes, file operations, read/poll streaming, and a broad ioctl surface for tuner/input/format/crop/control handling.
- Important symbols: `struct pvr2_v4l2_dev` wraps `video_device`; `struct pvr2_v4l2_fh` tracks per-open channel, stream reader, input map, waitqueue; `pvr2_ioctl_ops` binds V4L2 ioctls; `pvr2_v4l2_open/release/read/poll` implement lifetime and streaming; `pvr2_v4l2_create()` allocates/registers video and optional radio nodes; module params `video_nr`, `radio_nr`, `vbi_nr` control minor assignment.
- Dependencies: heavily depends on internal control/hardware APIs from `pvrusb2-hdw*`, `pvrusb2-context.h`, `pvrusb2-ioread.h`, plus V4L2 core (`v4l2_fh`, `video_register_device`, `video_ioctl2`).
- Integration role: translates generic V4L2 semantics into pvrusb2 control IDs (`PVR2_CID_*`), manages stream claiming and `pvr2_hdw_set_streaming()`, and tears down safely on disconnect via `check_func` / `pvr2_v4l2_internal_check()`.
- Risks: many setters ignore intermediate `pvr2_ctrl_set_value()` failures until commit; `pvr2_v4l2_internal_check()` dereferences `vp->dev_video` unconditionally; `read()` has split behavior for firmware mode vs MPEG stream mode; VBI format table exists but this file only registers video/radio here.
- Study notes: follow `pvr2_channel` ownership carefully; most ioctls are thin wrappers over control objects, so true hardware semantics live elsewhere.
