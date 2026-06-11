# Research: sources/bpf-next/lib/locking-selftest-spin.h

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/locking-selftest-spin.h`
- Purpose: macro shim for basic spinlock variants of the generic selftests.
- Important symbols/configuration: `LOCK -> L`, `UNLOCK -> U`, `INIT -> SI`.
- Dependencies/integration: expands common event templates into spinlock test functions.
- Risks/study notes: read/write lock macros are explicitly undefined to keep template usage honest.
