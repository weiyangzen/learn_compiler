# Research: sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/mac-fcc.c

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/mac-fcc.c`
Purpose: FCC (MPC82xx/CPM2) backend implementing `struct fs_ops` for the common `fs_enet` core. Important symbols: platform-data setup `do_pd_setup()`, `restart()` full hardware reprogramming sequence, multicast programming via CPM `CPM_CR_SET_GADDR`, interrupt helpers, register dump support, and `tx_restart()` workaround logic that rewinds `TBPTR`. Dependencies/integration: uses CPM2 APIs (`cpm_command`, `cpm_muram_alloc`), FCC register structs from arch headers, and is selected through OF matches in `fs_enet-main.c`. Risks/study notes: restart sequence zeroes the parameter RAM block byte-by-byte, `fen_gaddrl` is written from `gaddrh` in `restart()` which looks suspicious, and `tx_restart()` intentionally may retransmit already-ready buffers to recover from hardware errata.
