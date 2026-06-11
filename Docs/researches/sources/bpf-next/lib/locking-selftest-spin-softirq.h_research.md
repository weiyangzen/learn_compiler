# Research: sources/bpf-next/lib/locking-selftest-spin-softirq.h

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/locking-selftest-spin-softirq.h`
- Purpose: composition header selecting spinlock operations plus softirq context.
- Important symbols/configuration: includes `locking-selftest-spin.h` and `locking-selftest-softirq.h`.
- Dependencies/integration: used for non-RT softirq spinlock permutations.
- Risks/study notes: simple composition only.
