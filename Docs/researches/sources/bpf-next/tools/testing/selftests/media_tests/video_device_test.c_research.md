# Research: sources/bpf-next/tools/testing/selftests/media_tests/video_device_test.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/media_tests/video_device_test.c`
Purpose: manual V4L2 device stress test covering priority ioctls plus repeated capability/tuner queries.

Important symbols/configuration: `priority_test()` exercises `VIDIOC_G_PRIORITY`/`VIDIOC_S_PRIORITY`; `loop_test()` repeatedly issues `VIDIOC_QUERYCAP` and `VIDIOC_G_TUNER`; CLI expects `-d /dev/videoX`.

Dependencies: `linux/videodev2.h`, writable video node, real device support for tested ioctls.

Integration role: manual hot-unplug regression tool for V4L2 drivers.

Risks: no root check unlike media controller tools; tuner ioctl will legitimately fail on many devices; random iteration count can be very large.

Study notes: priority restoration in cleanup is a notable attempt to avoid leaving device state altered.
