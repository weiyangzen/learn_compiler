# Research: sources/bpf-next/include/linux/platform_data/amd_xdma.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/amd_xdma.h`
Platform-data equivalent for AMD XDMA. `xdma_chan_info` identifies channel direction, and `xdma_platdata` provides max channel count plus slave-map array metadata. Integration is simpler than QDMA but has the same risk pattern: DMA channel discovery/filtering relies on external code passing the right `void *` cookie and consistent `device_map_cnt`.
