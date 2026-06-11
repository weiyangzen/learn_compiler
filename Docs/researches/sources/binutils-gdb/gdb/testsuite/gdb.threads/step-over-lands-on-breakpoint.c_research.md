# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-lands-on-breakpoint.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-lands-on-breakpoint.c`
Purpose: verifies a step-over can land on an immediately following breakpoint in another thread. Important symbols: barrier, global `counter`, worker sequence `nop`/`nop`/`usleep`, main infinite loop wait breakpoint. Integration role: one thread provides adjacent instruction breakpoints, the other ensures step-over does not finish first accidentally. Risk: inline asm assumes target accepts `nop` syntax.
