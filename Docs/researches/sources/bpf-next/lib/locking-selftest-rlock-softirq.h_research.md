# Research: sources/bpf-next/lib/locking-selftest-rlock-softirq.h

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/locking-selftest-rlock-softirq.h`
- Purpose: composition header selecting rwlock read-lock operations plus softirq context.
- Important symbols/configuration: includes `locking-selftest-rlock.h` and `locking-selftest-softirq.h`.
- Dependencies/integration: feeds non-RT softirq permutations in `locking-selftest.c`.
- Risks/study notes: standalone meaning is purely preprocessor-level.
