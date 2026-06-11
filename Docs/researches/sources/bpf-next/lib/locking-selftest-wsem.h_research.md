# Research: sources/bpf-next/lib/locking-selftest-wsem.h

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/locking-selftest-wsem.h`
- Purpose: macro shim for rwsem write-lock flavored tests.
- Important symbols/configuration: `LOCK -> WSL`, `UNLOCK -> WSU`, `RLOCK -> RSL`, `WLOCK -> WSL`, `INIT -> RWSI`.
- Dependencies/integration: drives rwsem test generation in the lockdep selftest matrix.
- Risks/study notes: macro-only, but central to the “same scenario across lock class” design.
