# Research: sources/binutils-gdb/sim/testsuite/bfin/dbg_tr_umode.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/dbg_tr_umode.S`
Purpose: trace-buffer validation in user mode rather than supervisor mode. Supervisor code powers/enables tracing, drops to `STARTUSER`, user code performs jumps, and `EXCPT 0..3` trigger `XHANDLE`, which snapshots `TBUFSTAT` and several `TBUF` entries into `R2`/`R1`/`R0`/`R3`/`R4`/`R5`/`R6`/`R7`; the mainline then compares those snapshots with exact constants. Integration role: end-to-end trace visibility across privilege levels and exceptions.
