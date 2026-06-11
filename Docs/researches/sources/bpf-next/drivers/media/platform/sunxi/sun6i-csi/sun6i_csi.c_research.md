# Research: sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi.c

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi.c`
Top-level Sun6i CSI platform driver. Important symbols: `sun6i_csi_isp_detect/complete` for optional ISP integration, `sun6i_csi_v4l2_setup/cleanup` for standalone media/V4L2 registration, `sun6i_csi_interrupt` for overflow/frame/sync handling, runtime PM suspend/resume, and resource setup with regmap, exclusive mod clock rate, shared reset, IRQ, and PM. Dependencies: bridge/capture modules, regmap-backed register access, OF variants with per-SoC mod clock rates, and optionally `CONFIG_VIDEO_SUN6I_ISP`. Risks: interrupt recovery resets CSI on overflow but leaves higher-level state coordination to capture logic; behavior differs materially depending on whether an ISP graph endpoint exists. Study note: main architectural split is “standalone CSI” versus “CSI feeding ISP-owned media/V4L2 topology”.
