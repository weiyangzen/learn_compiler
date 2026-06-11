# Research: sources/bpf-next/net/sched/sch_red.c

Source group: `group-004134-c5ec873824f5`
Grouped report: `Docs/researches/groups/group-004134-c5ec873824f5_research.md`

## `sources/bpf-next/net/sched/sch_red.c`
- Purpose: implements `red`, a Random Early Detection AQM with ECN, adaptive mode, child queueing, qevents, and hardware offload support.
- Important symbols/config: `struct red_sched_data`, RED flags (`TC_RED_ECN`, `TC_RED_HARDDROP`, `TC_RED_NODROP`), `red_enqueue()`, `__red_change()`, `red_adaptative_timer()`, `q->qdisc` child, `qe_early_drop`, `qe_mark`.
- Core flow: `red_enqueue()` updates average queue length, decides `RED_DONT_MARK` / `RED_PROB_MARK` / `RED_HARD_MARK`, optionally ECN-marks or drops, then enqueues into the child qdisc; dequeue updates idling state when the child becomes empty.
- Dependencies: RED controller logic from `net/red.h`, ECN helpers, child FIFO creation, timer for adaptive tuning, tcf qevents, `ndo_setup_tc(..., TC_SETUP_QDISC_RED, ...)`.
- Integration role: qdisc id `"red"` is a one-child classful wrapper; the class interface mainly exposes that child.
- Risks: configuration is split between historical flag bits, validated bitfield attrs, and extra qevent block attrs; adaptive timer plus idle-period handling must stay synchronized with child backlog; offload must mirror software params and stats.
- Study notes: `__red_change()` is the main configuration hub; pairing it with `red_dump()` clarifies the netlink surface.
