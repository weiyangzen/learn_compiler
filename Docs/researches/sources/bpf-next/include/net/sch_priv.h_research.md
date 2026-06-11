# Research: sources/bpf-next/include/net/sch_priv.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/sch_priv.h`
- Purpose: private companion header for multiqueue qdisc support.
- Important symbols: `struct mq_sched` and the `mq_*` helper prototypes (`mq_init_common`, `mq_attach`, `mq_leaf`, `mq_walk`, etc.).
- Dependencies/integration: directly depends on `sch_generic.h`; intended for internal qdisc implementations such as `mq`/`mqprio`-style schedulers rather than generic consumers.
- Risks: class lookup/dump helpers imply shared assumptions about class IDs and per-queue child qdiscs; incorrect use would desynchronize user-visible class hierarchy from queue layout.
- Study notes: use this together with `Qdisc_class_ops` in `sch_generic.h`; it is a narrow support API, not a standalone subsystem.
