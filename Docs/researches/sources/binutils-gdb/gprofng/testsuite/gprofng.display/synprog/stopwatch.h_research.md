# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/stopwatch.h

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/stopwatch.h`
Shared interface declaring `hrtime_t`, `testtime`, logging helpers, and `stopwatch_t` fields used across `synprog`, helper workloads, and DSOs. It depends on external `gethrtime/gethrvtime` implementations and acts as the local ABI contract; study notes are that prototypes are old-style (`extern hrtime_t gethrtime ();`) and the globally shared `testtime` couples all workloads to one timing policy.
