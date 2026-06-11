# Research: sources/bpf-next/include/media/v4l2-dev.h

Source group: `group-003828-587113e91beb`
Grouped report: `Docs/researches/groups/group-003828-587113e91beb_research.md`

## `sources/bpf-next/include/media/v4l2-dev.h`
- Purpose/integration: defines the main video node abstraction `struct video_device`, file-op shim type `v4l2_file_operations`, device registration/unregistration APIs, priority management, debugfs root access, and media-pipeline helpers for V4L2 character devices.
- Key symbols/deps: `enum vfl_devnode_type` and `enum vfl_devnode_direction` classify node kind and RX/TX/M2M role; `enum v4l2_video_device_flags` tracks registration, fh usage, compatibility quirks, and read-only subdev nodes. Depends on kernel device/fs/cdev/poll primitives plus `videodev2.h` and `media-entity.h`; `video_device` links to `v4l2_device`, `v4l2_ctrl_handler`, `vb2_queue`, and `v4l2_ioctl_ops`.
- Risks/study notes: registration assumes a zeroed `video_device`; failure paths explicitly do not call `release()`, so drivers must clean up. `v4l2_disable_ioctl()` only marks bitmap state pre-registration. Media-controller pipeline helpers are single-pad convenience wrappers, so multi-pad assumptions should not be projected onto them.
