# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_dp.c

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_dp.c`
- Purpose: common datapath ring lifecycle code. It allocates/maps RX buffers (`nfp_net_rx_alloc_one()`), initializes ring metadata, allocates/frees TX and RX rings, writes ring hardware config (`nfp_net_*_ring_hw_cfg_write()`), clears queue programming, and provides top-level TX/control TX and VLAN strip helpers.
- Integration/risk/study notes: relies on DP ops indirection from `struct nfp_dp_ops`, control-BAR register macros from `nfp_net_ctrl.h`, XSK helpers, DMA APIs, XDP RXQ registration, and queue-controller bars. Risks are classic ring/DMA failure-path bugs, XSK vs normal-RX split behavior, descriptor-count power-of-two assumptions, and feature interactions such as metadata VLAN stripping vs legacy descriptor VLAN flags.
