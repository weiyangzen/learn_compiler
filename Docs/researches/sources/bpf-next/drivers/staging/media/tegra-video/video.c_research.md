# Research: sources/bpf-next/drivers/staging/media/tegra-video/video.c

Source group: `group-003341-a074012132e2`
Grouped report: `Docs/researches/groups/group-003341-a074012132e2_research.md`

## `sources/bpf-next/drivers/staging/media/tegra-video/video.c`
Purpose: top-level host1x “video” aggregate driver that owns the media device/V4L2 device and coordinates VI/CSI/VIP subdrivers.

- Important symbols: `tegra_v4l2_dev_release()` tears down channels when the final V4L2 device reference drops; `tegra_v4l2_dev_notify()` forwards subdevice events to the channel and forces vb2 queue error on source-change while streaming; `host1x_video_probe()` registers media/V4L2 devices, initializes host1x children, and in TPG mode synthesizes links/nodes immediately.
- Dependencies: host1x core, V4L2 event infrastructure, `tegra_v4l2_nodes_setup_tpg()`, and platform drivers exported from `video.h`.
- Integration role: central glue between host1x and the media graph, owning lifetime of the aggregate media/V4L2 objects while VI/CSI/VIP register as host1x clients beneath it.
- Risks: cleanup ordering is subtle because VI channels can outlive host1x client exit until userspace closes device nodes; TPG mode takes a different registration path from normal async graph mode.
- Study notes: `host1x_device_init()` is the point where sub-clients are expected to have probed and then run their `.init` hooks.
