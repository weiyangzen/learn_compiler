# Research: sources/elfutils/tests/deleted.c

Source group: `group-004722-96bb4756f4de`
Grouped report: `Docs/researches/groups/group-004722-96bb4756f4de_research.md`

## `sources/elfutils/tests/deleted.c`
Purpose: spawns a child process that closes stdio, relaxes ptrace restrictions when possible, and then blocks in `libfunc`, while the parent prints the child PID. Important symbols/config: `fork`, `PR_SET_PTRACER_ANY`, `libfunc`, parent-side `printf("%d\n", pid)`. Dependencies/integration: Linux ptrace policy, companion shared library/executable handling elsewhere in tests. Risk: platform-specific ptrace behavior and deliberate orphan-style long sleep. Study note: this is a process-fixture generator, not a verification program.
