# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfdk/dp.c

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfdk/dp.c`
- Purpose: core NFDK datapath for TX, RX, XDP-TX, NAPI polling, and control-vNIC traffic. Key symbols are `nfp_nfdk_tx()`, `nfp_nfdk_rx()`, `nfp_nfdk_poll()`, `nfp_nfdk_ctrl_tx_one()`, `nfp_nfdk_ctrl_poll()`, plus helpers for TSO/checksum/metadata/block alignment and TX completion.
- Important mechanics: TX builds variable-length descriptor chains in `struct nfp_nfdk_tx_desc`, inserts metadata (`NFDK_DESC_TX_CHAIN_META`) for port/VLAN/IPsec, handles GSO via `nfp_nfdk_tx_tso()`, and uses `data_pending` plus `NFDK_TX_DESC_BLOCK_CNT` boundaries to emit NOP-closing blocks. RX parses prepend metadata (`nfp_nfdk_parse_meta()`), updates checksum/hash/VLAN/IPsec state, optionally runs XDP, and either GROs locally or redirects to app-selected representors/control paths.
- Dependencies/integration/risk notes: tightly coupled to `nfp_net.h`, `nfp_net_dp.h`, `nfp_app.h`, crypto/IPsec helpers, Linux SKB/XDP/NAPI/DMA APIs, and the NFDK constants from `nfdk.h`; it is the main implementation behind `nfp_nfdk_ops`. Main study risks are descriptor-count bookkeeping, wrap/block-closure invariants, mixed head/frag DMA unmap error paths, XDP recycling via low bits in stored pointers, and metadata format sensitivity.
