# Research: sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/mac-scc.c

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/mac-scc.c`
Purpose: SCC backend for CPM1/CPM2-era Ethernet blocks under the common `fs_enet` core. Important symbols: `scc_cr_cmd()`, `restart()` SCC parameter RAM initialization, multicast programming through `CPM_CR_SET_GADDR`, and `fs_scc_ops`. Dependencies/integration: uses CPM MURAM allocation for BD storage, SCC register blocks from arch headers, and plugs into the same NAPI/open/close logic as other `fs_enet` backends. Risks/study notes: `setup_data()` ignores `do_pd_setup()`’s return value, register dump length uses `sizeof(scc_enet_t __iomem *)` rather than the full struct size, and stop logic polls `scc_sccm` rather than link/DMA completion state.
