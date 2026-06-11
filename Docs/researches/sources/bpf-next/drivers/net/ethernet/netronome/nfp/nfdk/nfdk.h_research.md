# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfdk/nfdk.h

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfdk/nfdk.h`
- Purpose: NFDK datapath ABI header defining TX descriptor/buffer layouts, block sizing, metadata bitfields, and exported entry points for poll/TX/control/ring-fill/IPsec.
- Important symbols/config: `NFDK_TX_MAX_DATA_PER_HEAD`, `NFDK_TX_MAX_DATA_PER_DESC`, `NFDK_TX_DESC_BLOCK_CNT`, `NFDK_TX_DESC_STOP_CNT`, `NFDK_TX_DESC_GATHER_MAX`, descriptor flag bits (`NFDK_DESC_TX_*`), metadata packing fields (`NFDK_META_*`), `struct nfp_nfdk_tx_desc`, `struct nfp_nfdk_tx_buf`, and `nfp_nfdk_headlen_to_segs()`.
- Integration/risk notes: shared contract for `dp.c` and `rings.c`, with compile-time IPsec stub/real declaration split on `CONFIG_NFP_NET_IPSEC`. The low-bit pointer tagging macros for XDP buffer recycling are subtle and worth checking against alignment assumptions.
