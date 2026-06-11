# Research: sources/bpf-next/net/sched/sch_codel.c

Source group: `group-004132-75ee23f11404`
Grouped report: `Docs/researches/groups/group-004132-75ee23f11404_research.md`

## `sources/bpf-next/net/sched/sch_codel.c`
- Purpose: plain CoDel qdisc implementation on top of generic `codel` helpers.
- Important symbols/config: `codel_sched_data` holds `codel_params`, `codel_vars`, `codel_stats`, plus `drop_overlimit`. `codel_qdisc_enqueue()` timestamps packets and tail-enqueues until `sch->limit`; `codel_qdisc_dequeue()` delegates to `codel_dequeue()` using local `drop_func()` and `dequeue_func()`. `codel_change()` parses `TCA_CODEL_{TARGET,LIMIT,INTERVAL,ECN,CE_THRESHOLD}` and trims the queue if the limit shrinks.
- Dependencies: `net/codel.h`, `codel_impl.h`, `codel_qdisc.h`, plus generic qdisc queue helpers and stats copy helpers.
- Integration role: compact wrapper that adapts generic CoDel logic to qdisc queue operations and rtnetlink ABI.
- Risks: behavior is mostly in shared CoDel library code, so wrapper correctness is in queue accounting and parameter scaling (`usec` to CoDel internal shifted time). `TCQ_F_CAN_BYPASS` toggles on limit, which affects fast path semantics.
- Study notes: compare this file against more complex CoDel-derived schedulers to see what logic lives in shared library code versus qdisc wrapper code.
