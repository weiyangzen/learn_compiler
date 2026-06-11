# Research: sources/bpf-next/net/sched/sch_skbprio.c

Source group: `group-004135-077bdf147ee9`
Grouped report: `Docs/researches/groups/group-004135-077bdf147ee9_research.md`

## `sources/bpf-next/net/sched/sch_skbprio.c`
Purpose: implements `skbprio`, a priority queueing discipline keyed directly by `skb->priority`, optimized for keeping high-priority packets under congestion.

Important symbols/configuration:
- `struct skbprio_sched_data` stores one `sk_buff_head` and `gnet_stats_queue` per priority, plus cached `highest_prio`/`lowest_prio`.
- `skbprio_enqueue()` admits when below `sch->limit`; when full, it drops from the tail of the currently lowest-priority queue if the new packet is higher priority.
- `calc_new_high_prio()` and `calc_new_low_prio()` rescan active queues when extremes empty.
- `skbprio_change()` only changes `sch->limit`.

Dependencies:
- qdisc core, skb queues, queue stats, `SKBPRIO_MAX_PRIORITY` from scheduler headers.

Integration role:
- Registers `"skbprio"` with class ops exposing per-priority stats as classes `1..SKBPRIO_MAX_PRIORITY`.

Risks:
- No fairness within a priority beyond FIFO.
- Priority range is truncated with `min(skb->priority, max_priority)`.
- Per-priority `qstats[].qlen` is passed to dump but never updated here; stats are backlog/drop-focused.

Study notes:
- Behavior is simplest if viewed as `N` FIFOs plus “evict from lowest priority on overflow”.
- The qdisc is classful only for stats/reporting, not hierarchical scheduling.
