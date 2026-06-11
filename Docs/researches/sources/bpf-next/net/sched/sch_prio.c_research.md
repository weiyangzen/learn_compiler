# Research: sources/bpf-next/net/sched/sch_prio.c

Source group: `group-004134-c5ec873824f5`
Grouped report: `Docs/researches/groups/group-004134-c5ec873824f5_research.md`

## `sources/bpf-next/net/sched/sch_prio.c`
- Purpose: implements `prio`, a classful strict-priority scheduler with configurable priority-to-band mapping and optional hardware offload.
- Important symbols/config: `struct prio_sched_data`, `prio_classify()`, `prio_tune()`, `prio_offload()`, `prio2band[]`, `bands`, per-band `queues[]`.
- Core flow: classification checks for direct class selection via `skb->priority`, otherwise runs tcf filters and falls back to `prio2band`; enqueue goes to the selected band; dequeue/peek always scan bands from highest to lowest priority.
- Dependencies: tcf filter/block APIs, per-band child qdiscs, netdevice offload hook `TC_SETUP_QDISC_PRIO`, and qdisc graft/offload helper.
- Integration role: qdisc id `"prio"` is the classic strict-priority classful scheduler; class IDs correspond to bands and can host child qdiscs.
- Risks: strict priority can starve lower bands by design; tuning allocates new child qdiscs before commit and purges removed ones afterward; filter results and `skb->priority` major/minor handling determine subtle fallback behavior.
- Study notes: compare `prio_classify()` with `multiq_classify()`; they share filter-first structure but differ in band selection semantics and dequeue fairness.
