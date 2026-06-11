# Research: sources/bpf-next/include/media/v4l2-ioctl.h

Source group: `group-003828-587113e91beb`
Grouped report: `Docs/researches/groups/group-003828-587113e91beb_research.md`

## `sources/bpf-next/include/media/v4l2-ioctl.h`
- Purpose/integration: declares the massive `v4l2_ioctl_ops` dispatch table used by V4L2 core ioctl handling, plus common ioctl/debug helpers, compat translation APIs, and 32-bit ABI shadow structs for time-dependent layouts.
- Key symbols/deps: `v4l2_ioctl_ops` covers format, buffer, stream, tuner, controls, DV timings, EDID, event subscription, and private/default ioctls; `video_usercopy()` and `video_ioctl2()` are the core dispatch entry points; `v4l2_event_time32` and `v4l2_buffer_time32` capture legacy userspace ABI variants. Depends on fs/poll/mutex/signal/compiler headers and `videodev2.h`.
- Risks/study notes: this is ABI-sensitive. Compat helpers (`v4l2_compat_*`, translated commands, time32 ioctls) exist because userspace layout differs across arch/time_t modes; any study of ioctl behavior should track both native and compat paths. The ops table is sparse by design, so “not implemented” often means NULL callback rather than an explicit stub.
