# Research: sources/bpf-next/drivers/net/wwan/mhi_wwan_mbim.c

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/mhi_wwan_mbim.c`
- Purpose: implements MBIM-over-MHI network data transport, including MBIM NTB/NDP framing on TX and MBIM de-aggregation/session dispatch on RX.
- Important symbols/configuration: `MHI_DEFAULT_MRU`, `MHI_MBIM_DEFAULT_MTU`, `struct mhi_mbim_context`, `struct mhi_mbim_link`; `mbim_tx_fixup()` prepends MBIM headers; `mhi_mbim_rx()` parses NTH16/NDP16 and dispatches per session; `mhi_net_skb_agg()` chains overflow fragments across MHI transfers.
- Dependencies/integration: uses MHI data channels, WWAN link ops, USB CDC NCM/MBIM structure definitions, RCU-protected per-session hash lists, delayed RX refill work, and netdevice stats via `u64_stats_sync`.
- Risks/study notes: RX validation is extensive but still trusts in-skb offsets after bounds checks; session handling mixes `if_id` and `session` values in hashing/list lookup, worth reading carefully when tracing mux IDs; aggregated fragment handling relies on `frag_list` chaining and exact overflow semantics from MHI.
