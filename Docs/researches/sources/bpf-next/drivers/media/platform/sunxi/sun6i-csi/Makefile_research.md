# Research: sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/Makefile

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/Makefile`
Builds `sun6i-csi.o` from `sun6i_csi.o`, `sun6i_csi_bridge.o`, and `sun6i_csi_capture.o`, gated by `CONFIG_VIDEO_SUN6I_CSI`. The object split reflects probe/resource logic, media-bridge logic, and capture/video-node logic. Study note: unlike Sun4i, this driver is explicitly decomposed around media graph roles.
