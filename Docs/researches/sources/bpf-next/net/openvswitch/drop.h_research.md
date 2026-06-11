# Research: sources/bpf-next/net/openvswitch/drop.h

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/drop.h`
- Purpose: centralizes Open vSwitch-specific skb drop reasons and maps them into the kernel-wide `skb_drop_reason` subsystem namespace.
- Important symbols: `OVS_DROP_REASONS(R)` X-macro list, `enum ovs_drop_reason`, `ovs_kfree_skb_reason(struct sk_buff *skb, enum ovs_drop_reason reason)`.
- Dependencies: relies on `linux/skbuff.h` and `net/dropreason.h`, especially `SKB_DROP_REASON_SUBSYS_OPENVSWITCH` and shift constants.
- Integration role: gives OVS code a typed reason enum while still calling generic `kfree_skb_reason()`.
- Risks: enum values are ABI-like for tracing/diagnostics; changing order or inserting items carelessly can break reason interpretation. The X-macro pattern means additions must stay synchronized with the subsystem base calculation.
- Study notes: `__OVS_DROP_REASON` is a namespaced base, not a usable reason; actual values follow it.
