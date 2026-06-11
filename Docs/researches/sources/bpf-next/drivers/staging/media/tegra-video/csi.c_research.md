# Research: sources/bpf-next/drivers/staging/media/tegra-video/csi.c

Source group: `group-003341-a074012132e2`
Grouped report: `Docs/researches/groups/group-003341-a074012132e2_research.md`

## `sources/bpf-next/drivers/staging/media/tegra-video/csi.c`
Purpose: common Tegra CSI subdevice implementation, covering TPG pad ops, streaming orchestration, DT channel discovery, runtime PM, and host1x client lifecycle.

- Important symbols: TPG format/size tables (`tegra_csi_tpg_fmts`, `tegra_csi_tpg_sizes`); subdev pad/video ops; `tegra_csi_calc_settle_time()` computes D-PHY settle values from CSI clock and upstream pixel rate; `tegra_csi_enable_stream()` and `tegra_csi_disable_stream()` coordinate runtime PM, MIPI calibration, source `s_stream`, and SoC `csi_*` ops.
- Dependencies: clocks, regulator, PM runtime, host1x, OF graph, Tegra MIPI calibration API, V4L2 subdev/async/media APIs, SoC hooks from `csi.h`, remote-source helpers from `vi.c`.
- Integration role: sits between upstream sensor/TPG and downstream VI channel, exposing a V4L2 subdevice per CSI channel and delegating hardware programming to `tegra20.c`/`tegra210.c`.
- Risks: many paths are compile-time gated by `CONFIG_VIDEO_TEGRA_TPG`; calibration and source stream ordering are subtle; `tegra_csi_channel_alloc()` can return success even after MIPI request failure by nulling `mipi`, which degrades functionality quietly.
- Study notes: channel allocation is graph-driven in normal mode and synthetic in TPG mode; `v4l2_set_subdev_hostdata()` is used later so CSI can reach its paired VI channel during stream control.
