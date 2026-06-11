# Research: sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-core.h

Source group: `group-002193-b775997225d0`
Grouped report: `Docs/researches/groups/group-002193-b775997225d0_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-core.h`

- Purpose: central internal interface for the ISI driver family, defining shared structs, enums, defaults, and cross-file function contracts.
- Important symbols: `struct mxc_isi_dev`, `mxc_isi_pipe`, `mxc_isi_video`, `mxc_isi_m2m`, `mxc_isi_crossbar`, and `mxc_isi_format_info`; pad IDs, default formats/colorimetry, resource bits, and model enum are all defined here.
- Dependencies: Linux media/V4L2/vb2 types plus forward declarations for clocks, regmap, debugfs, and mem2mem.
- Integration role: this is the internal ABI between `core`, `crossbar`, `hw`, `video`, `pipe`, `gasket`, `debug`, and optional `m2m` code.
- Risks: many behavioral contracts are implicit in comments and field naming rather than enforced by types, especially around locking, buffer-list ownership, channel resource accounting, and multi-plane DMA address handling.
- Study notes: the `CONFIG_VIDEO_IMX8_ISI_M2M` and `CONFIG_DEBUG_FS` stubs make optional subsystems compile away cleanly; default sink/source bus codes differ (`UYVY8_1X16` in, `YUV8_1X24` out), which matters when tracing format propagation.
