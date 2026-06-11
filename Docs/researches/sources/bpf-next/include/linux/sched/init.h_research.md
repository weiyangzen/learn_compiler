# Research: sources/bpf-next/include/linux/sched/init.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/init.h`
Purpose: scheduler initialization prototypes. It declares early init entry points only.
Key symbols: `sched_init()` and `sched_init_smp()`.
Integration / risks / study notes: no local logic; ordering and implementation live elsewhere. This header is part of boot-time init plumbing.
