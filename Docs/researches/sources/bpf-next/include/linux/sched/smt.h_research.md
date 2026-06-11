# Research: sources/bpf-next/include/linux/sched/smt.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/smt.h`
Purpose: SMT presence/query hooks for scheduler code. It wraps a static key indicating active SMT topology.
Key symbols: `sched_smt_present`, `sched_smt_active()`, `arch_smt_update()`.
Integration / risks / study notes: with `CONFIG_SCHED_SMT` disabled the query is a constant false. The use of a static key indicates this is performance-sensitive hotpath plumbing.
