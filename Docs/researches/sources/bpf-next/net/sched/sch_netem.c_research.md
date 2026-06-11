# Research: sources/bpf-next/net/sched/sch_netem.c

Source group: `group-004134-c5ec873824f5`
Grouped report: `Docs/researches/groups/group-004134-c5ec873824f5_research.md`

## `sources/bpf-next/net/sched/sch_netem.c`
- Purpose: implements `netem`, a network emulator qdisc supporting delay, jitter, loss, duplication, reordering, corruption, rate limiting, and slot-based transmission models.
- Important symbols/config: `struct netem_sched_data`, `struct disttable`, `struct netem_skb_cb`, loss models `CLG_RANDOM` / `CLG_4_STATES` / `CLG_GILB_ELL`, `slot_config`, `delay_dist`, `slot_dist`.
- Core flow: `netem_enqueue()` applies loss/ECN, duplication, corruption, and reordering decisions, computes send time using delay/rate models, and inserts packets into the internal time FIFO (`t_head`/`t_tail` plus `t_root` RB tree); `netem_dequeue()` releases ready packets, optionally through a child qdisc.
- Dependencies: qdisc watchdog, ECN helpers, GSO segmentation, `prandom`/`rnd_state`, RB trees, nested netlink parsing, and optional child qdisc layering via `q->qdisc`.
- Integration role: qdisc id `"netem"` is both a standalone emulator and a one-child classful wrapper for stacking with other qdiscs.
- Risks: the internal tfifo repurposes skb scratch storage, so enqueue/dequeue invariants are strict; duplication is explicitly blocked from mixing with other duplicating netems in the same tree; corruption of GSO packets segments and recursively re-enqueues, which complicates backlog accounting.
- Study notes: follow `netem_change()` carefully; most behavior comes from netlink-controlled state, and enqueue order matters for understanding emergent effects.
