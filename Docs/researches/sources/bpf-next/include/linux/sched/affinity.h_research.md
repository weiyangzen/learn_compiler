# Research: sources/bpf-next/include/linux/sched/affinity.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/affinity.h`
Purpose: thin wrapper header for affinity-related scheduler users. It only includes `linux/sched.h`.
Key symbols: none locally; consumers get affinity APIs from the main scheduler header.
Integration / risks / study notes: this exists as include-path organization rather than logic. Any behavioral analysis must be done in `sched.h` and implementation files, not here.
