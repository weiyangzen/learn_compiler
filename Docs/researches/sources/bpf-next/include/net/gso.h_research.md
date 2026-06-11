# Research: sources/bpf-next/include/net/gso.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/gso.h`
- Purpose: shared Generic Segmentation Offload helpers and per-skb GSO control-block layout.
- Important symbols: `struct skb_gso_cb`, `SKB_GSO_CB()`, tunnel-header/headroom helpers, checksum reset/make helpers, and segmentation entry points like `skb_gso_segment()`.
- Dependencies/integration: uses the upper half of `skb->cb` (`SKB_GSO_CB_OFFSET 32`), so coexistence with other control-block users is layout-sensitive.
- Risks/study notes: `gso_pskb_expand_head()` adjusts stored `mac_offset` after reallocation; checksum helpers are aware of remote-checksum offload and must not be bypassed casually.
