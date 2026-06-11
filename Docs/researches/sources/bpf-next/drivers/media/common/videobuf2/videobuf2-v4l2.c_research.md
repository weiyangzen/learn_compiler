# Research: sources/bpf-next/drivers/media/common/videobuf2/videobuf2-v4l2.c

Source group: `group-002104-24c866696b73`
Grouped report: `Docs/researches/groups/group-002104-24c866696b73_research.md`

## `sources/bpf-next/drivers/media/common/videobuf2/videobuf2-v4l2.c`
Purpose: V4L2-facing wrapper around `vb2-core`, handling `struct v4l2_buffer` translation, ioctl/file-op helpers, request API validation, and queue ownership policy.

Important symbols/configuration:
- `v4l2_buf_ops` supplies `verify_planes_array`, `fill_user_buffer`, `fill_vb2_buffer`, `copy_timestamp`, and per-buffer init callbacks to the core.
- `vb2_fill_vb2_v4l2_buffer()` imports userspace buffer metadata; `__fill_v4l2_buffer()` exports queue state back to userspace.
- `vb2_reqbufs`, `vb2_create_bufs`, `vb2_qbuf`, `vb2_dqbuf`, `vb2_streamon/off`, `vb2_expbuf` are the main V4L2 wrappers.
- `vb2_ioctl_*` and `vb2_fop_*` are boilerplate helpers for driver `ioctl_ops` and `file_operations`.

Dependencies/integration:
- Depends on V4L2 core types, media requests, `video_device`, `v4l2_fh`, and the `vb2_core_*` API.
- This is the standard front door for V4L2 drivers using VB2.

Risks:
- `bytesused == 0` is tolerated only as a compatibility path; behavior depends on `allow_zero_bytesused`.
- Request mode requires extra driver ops (`buf_request_complete`, and for output queues `buf_out_validate`) plus a usable queue lock.
- Queue owner tracking is file-based and affects `REQBUFS`, `CREATE_BUFS`, file-I/O, and release flows.

Study notes:
- The key mental split is between core buffer state and V4L2 ABI translation.
- `vb2_set_flags_and_caps()` is where queue capabilities become visible to userspace.
