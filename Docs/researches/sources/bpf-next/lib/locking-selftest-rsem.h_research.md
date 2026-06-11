# Research: sources/bpf-next/lib/locking-selftest-rsem.h

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/locking-selftest-rsem.h`
- Purpose: macro shim for rwsem read-lock flavored test generation.
- Important symbols/configuration: `LOCK -> RSL`, `UNLOCK -> RSU`, `RLOCK -> RSL`, `WLOCK -> WSL`, `INIT -> RWSI`.
- Dependencies/integration: used for rwsem-specific variants in the large selftest matrix.
- Risks/study notes: contrasts directly with `rlock.h`; the selftests exploit the fact that rwsems do not allow the same recursive read patterns as queued rwlocks here.
