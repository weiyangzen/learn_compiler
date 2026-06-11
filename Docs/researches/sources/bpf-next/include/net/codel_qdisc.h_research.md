# Research: sources/bpf-next/include/net/codel_qdisc.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/codel_qdisc.h`
Purpose: qdisc-specific glue for storing CoDel metadata inside `skb->cb`. Important symbols: `struct codel_skb_cb`, `get_codel_cb()`, `codel_get_enqueue_time()`, `codel_set_enqueue_time()`. Dependencies/integration: requires qdiscs using CoDel to reserve `struct codel_skb_cb` in their private skb control buffer layout and validates that via `qdisc_cb_private_validate()`. Risks/study notes: any qdisc that reuses `skb->cb` incorrectly will corrupt CoDel timing/memory accounting.
