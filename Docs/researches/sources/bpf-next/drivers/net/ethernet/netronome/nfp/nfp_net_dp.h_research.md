# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_dp.h

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_dp.h`
- Purpose: shared datapath helper header. It defines DMA map/sync/unmap helpers for RX buffers, ring-space tests such as `nfp_net_tx_full()`, interrupt unmasking, DP version enum, and the `struct nfp_dp_ops` vtable for NFD3/NFDK-specific implementations.
- Integration/risk/study notes: every fast-path implementation depends on these helpers matching the RX buffer layout (`NFP_NET_RX_BUF_HEADROOM`, `NFP_NET_RX_BUF_NON_DATA`) and queue semantics. Study the ops contract carefully: common code assumes the implementation provides correct TX reset/free/allocation semantics and debugfs TX descriptor printing.
