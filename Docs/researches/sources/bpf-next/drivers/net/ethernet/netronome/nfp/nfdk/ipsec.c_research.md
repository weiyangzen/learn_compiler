# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfdk/ipsec.c

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfdk/ipsec.c`
- Purpose: tiny TX-side IPsec helper that augments NFDK TX metadata flags when hardware ESP checksum offload is available.
- Important symbols/deps/risk: `nfp_nfdk_ipsec_tx()` inspects `xfrm_input_state(skb)` and `ip_hdr(skb)`, then sets `NFDK_DESC_TX_L3_CSUM` for IPv4 and always `NFDK_DESC_TX_L4_CSUM` when `NETIF_F_HW_ESP_TX_CSUM` is present. Integration is via `dp.c`; study note is that this file only adjusts flags and assumes earlier IPsec metadata preparation already happened.
