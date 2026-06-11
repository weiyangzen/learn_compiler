# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-fh.c

Source group: `group-002272-7d3d09e22b14`
Grouped report: `Docs/researches/groups/group-002272-7d3d09e22b14_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-fh.c`
- Purpose: common setup/teardown for `struct v4l2_fh`, the per-open-file V4L2 handle carrying priority, controls, and event state.
- Important symbols: `v4l2_fh_init()`, `v4l2_fh_add()`, `v4l2_fh_open()`, `v4l2_fh_del()`, `v4l2_fh_exit()`, `v4l2_fh_release()`, `v4l2_fh_is_singular()`.
- Dependencies: V4L2 priority handling, event core, media-source disable path, and `video_device` bookkeeping (`fh_list`, `fh_lock`, `valid_ioctls`).
- Integration role: drivers using the standard V4L2 filehandle model call these helpers from open/release paths to get priority ioctls, event queues, and control-handler inheritance “for free”.
- Risks: `v4l2_fh_is_singular()` calls `list_is_singular(&fh->list)`, which is unusual because `list_is_singular()` normally expects the list head, not a member node; this is worth verifying if singular-open behavior matters.
- Study notes: `v4l2_fh_init()` sets `VIDIOC_G_PRIORITY`/`VIDIOC_S_PRIORITY` bits directly because generic valid-ioctl derivation cannot infer fh usage.
