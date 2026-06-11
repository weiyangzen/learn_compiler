# Research: sources/bpf-next/include/linux/llc.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/llc.h`
- Purpose: small internal header for IEEE 802.2 LLC SAP bookkeeping.
- Important symbols: dynamic SAP range constants `LLC_SAP_DYN_*` and `llc_ui_skb_cb(__skb)` for interpreting `skb->cb` as `struct sockaddr_llc`.
- Dependencies/integration: extends UAPI `linux/llc.h`; networking code using LLC sockets can stash per-packet LLC addressing in the skb control buffer.
- Risks/study notes: `skb->cb` is a shared scratch area, so users must coordinate ownership carefully.
