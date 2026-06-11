# Research: sources/binutils-gdb/sim/testsuite/bfin/dbg_jmp_src_kill.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/dbg_jmp_src_kill.S`
Purpose: ensure unconditional `JUMP` source instructions are still tracked in the trace buffer when they are killed at various pipeline stages by an exception. `IGV15_ISR` again emits `EXCPT` plus staged `NOP`s, but uses `JUMP 4` rather than conditional branches. Integration role: the jump-specific member of the trace-source-kill family; like the others, it is very layout- and pipeline-sensitive.
