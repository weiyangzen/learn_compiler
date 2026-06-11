# Research: sources/bpf-next/drivers/soc/sunxi/sunxi_mbus.c

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/sunxi/sunxi_mbus.c`
- Purpose/integration: Arch init quirk layer that attaches a platform-bus notifier and fixes DMA offsets for legacy Allwinner devices that DMA over MBUS without proper DT interconnect description.
- Key details/risks: `sunxi_mbus_devices[]` is the compatibility allowlist, `sunxi_mbus_platforms[]` gates the whole feature, and `sunxi_mbus_notifier()` calls `dma_direct_set_offset(dev, PHYS_OFFSET, 0, SZ_4G)` unless the node already has `interconnects`. Risk is compatibility-list maintenance: missing entries silently lose the quirk, while stale entries could override DMA setup on boards that should now rely on DT.
