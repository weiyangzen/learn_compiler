# Research: sources/bpf-next/drivers/staging/media/tegra-video/vi.c

Source group: `group-003341-a074012132e2`
Grouped report: `Docs/researches/groups/group-003341-a074012132e2_research.md`

## `sources/bpf-next/drivers/staging/media/tegra-video/vi.c`
Purpose: common Tegra VI video-node layer: buffer queueing, userspace ioctls, format negotiation, async media-graph discovery, per-channel initialization, and host1x client lifecycle.

- Important symbols: vb2 ops (`tegra_channel_queue_setup`, `buffer_prepare`, `buffer_queue`, stream start/stop wrappers); format helpers (`tegra_get_format_*`, `__tegra_channel_try_format`, `tegra_channel_set_format`); graph logic built around `struct tegra_vi_graph_entity`, notifier callbacks, and `tegra_vi_graph_parse_one()/build()`; TPG helpers `tegra_v4l2_nodes_setup_tpg()` and `vi_tpg_fmts_bitmap_init()`.
- Dependencies: V4L2/video/vb2/media-controller/async-notifier APIs, OF graph/fwnode parsing, runtime PM, host1x, SoC ops from `vi.h`, CSI helpers from `csi.c`.
- Integration role: this is the userspace-facing heart of the driver, creating `video_device`s, binding them to media graphs, forwarding controls/format ioctls to upstream subdevices, and invoking SoC capture backends.
- Risks: `__v4l2_subdev_state_alloc()` is called despite the in-code FIXME saying drivers should not use it; graph parsing is recursive and channel-local, so malformed DT can partially initialize some channels and skip others; gang-port selection is width-based (`> 1920`) and may not fit every upstream topology.
- Study notes: bridge subdev and source subdev are handled separately; control inheritance merges upstream sensor controls into the VI node and synthesizes local H/V flip controls when the SoC supports them.
