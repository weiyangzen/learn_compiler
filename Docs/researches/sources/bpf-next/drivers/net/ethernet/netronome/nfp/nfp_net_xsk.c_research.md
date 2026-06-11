# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_xsk.c

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_xsk.c`
- Purpose: AF_XDP zero-copy support on RX, plus pool install/wakeup plumbing. It stashes `xdp_buff` state into ring software descriptors, fills the RX freelist from `xsk_buff_pool`, frees/drops XSK-backed buffers, maps/unmaps pool DMA, and reconfigures the datapath when a pool is added or removed.
- Integration/risk/study notes: depends on XDP/XSK kernel APIs, ring geometry helpers, cloned DP reconfiguration, and firmware requirements (`rx_offset == DYNAMIC`, chained metadata enabled, no NFDK support). Risks are pool lifetime vs reconfiguration, DMA mapping correctness, and queue wakeup assumptions during interface transitions.
