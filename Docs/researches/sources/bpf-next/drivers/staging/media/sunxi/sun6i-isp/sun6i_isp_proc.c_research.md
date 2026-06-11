# Research: sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_proc.c

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_proc.c`
Implements the ISP processor subdevice: media-bus format support, async remote-source discovery/linking for CSI inputs, stream start/stop with runtime PM and hardware configuration, IRQ enable/clear, and subdev pad/video ops. Integration role is central: it bridges external sensor/CSI subdevs to the internal ISP, then coordinates tables, params, and capture setup when streaming begins. Risks are reliance on a single remote source pad, very limited format set, no scaling/cropping logic here, and enable/disable sequencing that must stay consistent with the shared state-update mechanism.
