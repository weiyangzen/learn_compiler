# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/vfork-multi-inferior.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/vfork-multi-inferior.c`
Purpose: repeated `vfork`/`waitpid` test with a breakpointable parent-side hook. Important symbols: `should_break_here`, loop over `NR_LOOPS`, `_exit(12)`, `waitpid` assertions. Dependencies/role: depends on compile-time `NR_LOOPS` from the harness; parent verifies child exit status before hitting the breakpoint site. Risks/study notes: build will fail unless `NR_LOOPS` is defined externally.
