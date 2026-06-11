# Research: sources/bpf-next/lib/locking-selftest-wlock-softirq.h

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/locking-selftest-wlock-softirq.h`
- Purpose: composition header selecting rwlock write-lock operations plus softirq context.
- Important symbols/configuration: includes `locking-selftest-wlock.h` and `locking-selftest-softirq.h`.
- Dependencies/integration: used for non-RT softirq write-lock permutations.
- Risks/study notes: macro-only header.
