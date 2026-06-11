# Research: sources/bpf-next/lib/locking-selftest-wlock-hardirq.h

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/locking-selftest-wlock-hardirq.h`
- Purpose: composition header selecting rwlock write-lock operations plus hardirq context.
- Important symbols/configuration: includes `locking-selftest-wlock.h` and `locking-selftest-hardirq.h`.
- Dependencies/integration: used for hardirq write-lock permutation generation.
- Risks/study notes: macro-only header.
