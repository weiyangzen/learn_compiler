# Research: sources/bpf-next/include/media/videobuf2-v4l2.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/media/videobuf2-v4l2.h`
- Purpose: V4L2-facing wrapper layer over vb2 core, mapping `struct v4l2_buffer`/ioctl/file-ops semantics onto generic vb2 queues.
- Important symbols: `struct vb2_v4l2_buffer`, wrapper APIs (`vb2_reqbufs`, `vb2_qbuf`, `vb2_dqbuf`, `vb2_streamon`, `vb2_queue_init_name`, etc.), ioctl helpers (`vb2_ioctl_*`), file-op helpers (`vb2_fop_*`), request hooks, and `VB2_V4L2_FL_SUPPORTS_M2M_HOLD_CAPTURE_BUF`.
- ABI checks: compile-time assertions enforce `VB2_MAX_FRAME == VIDEO_MAX_FRAME` and `VB2_MAX_PLANES == VIDEO_MAX_PLANES`, ensuring vb2 internal limits match V4L2 ABI expectations.
- Integration role: the normal entry point for V4L2 drivers. It serializes queue ownership, validates buffer types/memory models, translates to/from userspace structs, and handles V4L2-specific request/event behavior.
- Risks: `struct vb2_v4l2_buffer` duplicates a `planes[]` array beyond the embedded `vb2_buffer`; consumers must know whether they are working with the generic or V4L2 wrapper view. Queue ownership and request_fd semantics are also easy to misuse.
- Study notes: if reviewing a V4L2 driver, most ioctl/file-op methods should be thin wrappers around these helpers; large deviations are usually where bugs or subsystem-specific behavior live.
