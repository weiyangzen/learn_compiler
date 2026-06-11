# Research: sources/bpf-next/include/linux/of_reserved_mem.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/of_reserved_mem.h`
- DT reserved-memory assignment API. It models reserved regions, region-specific ops, and per-device attachment/release helpers.
- Important symbols/config: `struct reserved_mem`, `struct reserved_mem_ops`, `RESERVEDMEM_OF_DECLARE`, `of_reserved_mem_device_init_by_idx()/by_name()`, `of_reserved_mem_lookup()`, and region-to-resource/count helpers. Real behavior depends on `CONFIG_OF_RESERVED_MEM`.
- Dependencies/integration: builds on the `_OF_DECLARE` mechanism from `of.h`, so reserved-memory providers self-register by compatible string. Device attachment is usually part of DMA/shared-memory bring-up.
- Risks/study notes: the convenience wrapper `of_reserved_mem_device_init(dev)` implicitly uses `dev->of_node` index 0. Provider ops include both FDT-node-time and device-time hooks, so initialization spans early boot and later device probe.
