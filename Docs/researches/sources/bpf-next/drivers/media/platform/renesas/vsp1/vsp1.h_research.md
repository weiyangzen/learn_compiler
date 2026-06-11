# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1.h

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1.h`
This is the central VSP1 device header: it defines feature bits, per-SoC capability description in `struct vsp1_device_info`, the runtime device object `struct vsp1_device`, and the basic MMIO helpers `vsp1_read()`/`vsp1_write()`. Integration-wise it is the hub between probe/PM, entity creation, DRM/UAPI mode selection, and hardware feature gating; the key study note is that `info->uapi` switches the whole driver between a userspace media-graph model and an internally managed display pipeline.
