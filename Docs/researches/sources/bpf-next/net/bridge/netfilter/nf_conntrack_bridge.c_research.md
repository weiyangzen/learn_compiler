# Research: sources/bpf-next/net/bridge/netfilter/nf_conntrack_bridge.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/nf_conntrack_bridge.c`
Purpose: bridge-native IPv4/IPv6 conntrack integration, including defragmentation, conntrack entry creation/confirmation, and optional re-fragmentation on egress.

Important symbols/configuration: `nf_ct_bridge_pre()` identifies eligible IP/IPv6 bridged traffic, trims/validates skb, defrags via `nf_ct_br_defrag4/6()`, and calls `nf_conntrack_in()` under an adjusted protocol family; `nf_ct_bridge_in()` avoids confirming cloned/promisc bridge traffic incorrectly; `nf_ct_bridge_post()` confirms and re-fragments using `nf_ct_bridge_refrag()`; `bridge_info` registers the hook set with `nf_ct_bridge_register()`.

Dependencies and integration: depends on bridge skb control block fields like `frag_max_size` and `promisc`, generic conntrack core, IPv4/IPv6 fragment helpers, bridge transmit helper `br_dev_queue_push_xmit`, and VLAN-tag preservation in fragment restore/save logic.

Risks: fragmentation handling is the hard part: skb geometry preservation, checksum cleanup, cb save/restore, VLAN/MAC restoration, and slow-path vs frag-list behavior are easy bug sources; packet ownership changes (`NF_STOLEN`) must align with fragmentation outcomes.

Study notes: this file effectively recreates enough L3 context around bridged L2 packets to reuse normal conntrack machinery without the older `br_netfilter` model.
