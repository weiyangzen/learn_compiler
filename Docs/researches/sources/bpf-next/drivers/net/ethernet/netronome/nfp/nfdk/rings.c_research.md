# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfdk/rings.c

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfdk/rings.c`
- Purpose: NFDK ring lifecycle support and datapath ops registration. It allocates/frees/reset TX rings, prints descriptors for diagnostics, and publishes `nfp_nfdk_ops`.
- Important symbols/config: `nfp_nfdk_tx_ring_alloc()` scales TX ring entries by `NFDK_TX_DESC_PER_SIMPLE_PKT`; `nfp_nfdk_tx_ring_reset()` walks outstanding descriptors, unmaps DMA, frees SKBs, and handles NOP-closed blocks; `NFP_NFDK_CFG_CTRL_SUPPORTED` advertises the capability mask exposed through `nfp_dp_ops`.
- Integration/risk notes: depends on `nfp_net_tx_ring` state established by the common datapath and on `nfdk.h`’s descriptor accounting rules. Buffer alloc/free hooks are currently no-ops, so any future per-ring software-buffer state must fit that contract.
