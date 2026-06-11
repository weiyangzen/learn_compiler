# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_debugfs.c

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_debugfs.c`
- Purpose: exposes per-vNIC/per-queue debugfs views for RX, TX, and XDP rings. `nfp_rx_q_show()` and `__nfp_tx_q_show()` dump descriptor contents, queue pointers, DMA addresses, and XSK-vs-page-frag state.
- Integration/risk/study notes: depends on `struct nfp_net[_r_vector|_rx_ring|_tx_ring]`, queue controller pointer reads, and DP-specific TX descriptor printers via `nfp_net_debugfs_print_tx_descs()`. Access is guarded with `rtnl_lock()` and runtime checks, but it is still a low-level diagnostic surface tightly coupled to in-memory ring layout and should be read as debugging, not stable ABI.
