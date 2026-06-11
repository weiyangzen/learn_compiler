# Research: sources/bpf-next/tools/testing/selftests/sched_ext/maybe_null.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/maybe_null.c`
Purpose: verifier-focused harness: the guarded skeleton must load, while two unguarded variants must fail to load. Dependencies/integration: uses `*_open_and_load()` for three skeletons and no struct_ops attach. Risks/study notes: tests verifier type rules rather than runtime behavior, so failures indicate static safety policy changes.
