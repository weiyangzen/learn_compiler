# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/attach-twice.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/attach-twice.c`
Purpose: stress attach semantics by having a child `ptrace(PTRACE_ATTACH)` its parent while the harness may also attach. Important dependencies are platform-specific `ptrace` variants and the fallback `sleep(600)`; risk is OS-specific ptrace behavior, which is exactly what the test wants.
