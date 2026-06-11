# Research: sources/bpf-next/net/sched/sch_fq.c

Source group: `group-004133-5ad1857e2094`
Grouped report: `Docs/researches/groups/group-004133-5ad1857e2094_research.md`

## `sources/bpf-next/net/sched/sch_fq.c`
Purpose: implements `fq`, a per-flow fair queue with pacing support, delayed-flow scheduling, and limited priority banding.

- Core state is `struct fq_sched_data`: per-flow RB-tree hash table `fq_root`, `internal` fastpath flow, delayed-flow tree `delayed`, three `band_flows[]`, pacing knobs (`flow_max_rate`, `offload_horizon`, `low_rate_threshold`, `timer_slack`, `horizon`, `horizon_drop`), and many counters.
- `struct fq_flow` is central: each flow owns a FIFO-plus-rbtree packet queue, per-flow credit, band, pacing timestamp `time_next_packet`, and anchors into both the hash RB-tree and delayed RB-tree.
- `fq_classify()` prefers `skb->sk` identity, falls back to orphan hashing for listeners/TIME_WAIT/TCP_CLOSE, and can route to `internal` fastpath if `fq_fastpath_check()` decides the packet can bypass full fair-queue handling without breaking pacing/order constraints.
- Enqueue handles per-band limits, timestamp normalization, horizon capping/dropping, per-flow allocation/lookup, and flow activation into `new_flows`. Dequeue alternates across bands and per-band new/old RR lists, throttles paced flows into `delayed`, and updates ECN CE if packet lateness exceeds `ce_threshold`.
- Configuration is netlink-driven through `fq_policy` and `fq_change()`, including bucket count resizing via `fq_resize()`, compressed `prio2band` storage, configurable band weights, and pacing-related thresholds.
- Risks: ordering and pacing invariants are delicate. Fastpath eligibility depends on queue emptiness, delayed-flow horizon, and socket pacing state. Rehashing and GC must preserve `flows`/`inactive_flows` counts exactly. `fq_change()` drops backlog after config changes, so operator-visible behavior can change immediately.
- Study notes: this is one of the most sophisticated qdiscs in the subset; follow `fq_enqueue()`, `fq_dequeue()`, and `fq_change()` first, then study `fq_gc()`/`fq_resize()` for lifecycle behavior.
