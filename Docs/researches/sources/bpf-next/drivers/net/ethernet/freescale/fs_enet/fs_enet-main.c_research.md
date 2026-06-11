# Research: sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/fs_enet-main.c

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/fs_enet-main.c`
Purpose: common network-stack-facing implementation for legacy `fs_enet`, including NAPI poll loop, TX/RX ring handling, interrupt dispatch, phylink glue, ethtool hooks, open/close, timeout recovery, and platform probe/remove. Important symbols: `fs_enet_napi()`, `fs_enet_interrupt()`, `fs_enet_start_xmit()`, `fs_init_bds()`, `fs_cleanup_bds()`, `fs_enet_probe()`, and the `fs_enet_netdev_ops`/`fs_enet_phylink_mac_ops` tables. Dependencies/integration: delegates hardware-specific behavior through `struct fs_ops`, uses descriptor macros from `fs_enet.h`, binds PHYs with phylink, and registers OF-compatible devices backed by SCC/FCC/FEC ops. Risks/study notes: RX path switches between copybreak and buffer replacement, TX path handles fragmented skbs with one BD per fragment, timeout recovery restarts phylink instead of low-level DMA directly, and open/close correctness depends on backend `restart/stop` implementations.
