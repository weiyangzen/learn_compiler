# Research: sources/bpf-next/include/linux/sched/types.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/types.h`
Purpose: shared simple type definitions for scheduler code. It currently defines `struct task_cputime`.
Key symbols: `struct task_cputime { stime, utime, sum_exec_runtime; }`.
Integration / risks / study notes: despite its simplicity, this type is reused across scheduler, signal, and proc/accounting APIs, so field meanings are stable and widely depended on.
