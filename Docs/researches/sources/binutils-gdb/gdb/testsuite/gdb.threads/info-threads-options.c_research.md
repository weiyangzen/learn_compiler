# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/info-threads-options.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/info-threads-options.c`
Purpose: exercises `info threads` options with threads stopped in different states. Important symbols: `NUM`, barrier, `stop_here`, `spin`, `work`; even IDs stop at a breakpoint, odd IDs spin. Integration role: main and a subset of workers provide heterogeneous thread states for listing. Risk: workers that spin never terminate; debugger controls the end.
