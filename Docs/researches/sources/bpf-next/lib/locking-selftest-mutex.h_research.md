# Research: sources/bpf-next/lib/locking-selftest-mutex.h

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/locking-selftest-mutex.h`
- Purpose: macro shim selecting mutex lock/unlock/init operations for generated selftests.
- Important symbols/configuration: `LOCK -> ML`, `UNLOCK -> MU`, `INIT -> MI`.
- Dependencies/integration: consumed by `locking-selftest.c` before `GENERATE_TESTCASE(...)` expansions.
- Risks/study notes: intentionally undefines unrelated read/write lock macros to prevent accidental reuse.
