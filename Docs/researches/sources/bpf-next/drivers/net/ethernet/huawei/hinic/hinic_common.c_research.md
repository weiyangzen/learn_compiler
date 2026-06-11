# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_common.c

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_common.c`
- Small utility file providing endian conversion helpers over u32 arrays and DMA scatter-gather entry packing/unpacking.
- Important symbols are `hinic_cpu_to_be32()`, `hinic_be32_to_cpu()`, `hinic_set_sge()`, and `hinic_sge_to_dma()`.
- Dependencies are basic Linux endian/DMA helpers plus `struct hinic_sge` from the local header; integration role is low-level hardware marshalling reused by command/data paths.
- Risk is modest but real: the endian helpers silently operate on `len / sizeof(u32)` and ignore tail bytes, so callers must pass aligned whole-u32 buffer sizes.
