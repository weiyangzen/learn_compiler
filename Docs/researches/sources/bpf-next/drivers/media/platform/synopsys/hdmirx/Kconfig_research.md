# Research: sources/bpf-next/drivers/media/platform/synopsys/hdmirx/Kconfig

Source group: `group-002218-53ab060c0199`
Grouped report: `Docs/researches/groups/group-002218-53ab060c0199_research.md`

## `sources/bpf-next/drivers/media/platform/synopsys/hdmirx/Kconfig`
Defines `VIDEO_SYNOPSYS_HDMIRX` as a Rockchip-oriented HDMI RX capture driver with V4L2 subdev/media-controller, VB2 DMA-contig, CEC, and HDMI dependencies. The secondary `VIDEO_SYNOPSYS_HDMIRX_LOAD_DEFAULT_EDID` option changes out-of-box behavior by preloading a Linux Foundation-branded EDID, otherwise userspace must supply EDID before the driver is practically usable. Study note: this Kconfig makes EDID policy a build-time product decision, not runtime policy.
