# Research: sources/bpf-next/lib/locking-selftest-spin-hardirq.h

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/locking-selftest-spin-hardirq.h`
- Purpose: composition header selecting spinlock operations plus hardirq context.
- Important symbols/configuration: includes `locking-selftest-spin.h` and `locking-selftest-hardirq.h`.
- Dependencies/integration: drives hardirq-safe spinlock permutations in `locking-selftest.c`.
- Risks/study notes: simple composition only.
