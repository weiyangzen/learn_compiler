# Research: sources/bpf-next/lib/locking-selftest-rtmutex.h

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/locking-selftest-rtmutex.h`
- Purpose: macro shim for RT-mutex variants of the generic locking selftests.
- Important symbols/configuration: `LOCK -> RTL`, `UNLOCK -> RTU`, `INIT -> RTI`.
- Dependencies/integration: only active when `CONFIG_RT_MUTEXES` paths in `locking-selftest.c` are built.
- Risks/study notes: read/write lock macros are intentionally undefined because RT mutexes are exclusive-only.
