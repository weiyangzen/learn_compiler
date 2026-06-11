# Research: sources/bpf-next/lib/locking-selftest-rlock.h

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/locking-selftest-rlock.h`
- Purpose: macro shim for rwlock read-lock flavored test generation.
- Important symbols/configuration: `LOCK -> RL`, `UNLOCK -> RU`, `RLOCK -> RL`, `WLOCK -> WL`, `INIT -> RWI`.
- Dependencies/integration: lets one event template instantiate “same scenario, read-lock semantics”.
- Risks/study notes: this is why many selftests can compare write-lock and read-lock lockdep behavior with minimal duplicated code.
