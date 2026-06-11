# Research: sources/binutils-gdb/sim/testsuite/bfin/c_interr_pending.S

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_pending.S`
Purpose: Blackfin operating-environment interrupt regression for pending hardware-timer delivery across `CLI`/`STI`; it builds an EVT table, arms timer MMRs (`TCNTL/TPERIOD/TCOUNT/TSCALE`), then proves the timer IRQ stays pending until interrupts are re-enabled. Key symbols are `THANDLE` (`R7 += R6`), `I7HANDLE` (`P1 += 1`), `I15HANDLE` (jumps via `RETI` into `START`), plus `WR_MMR/RD_MMR`, `CHECKREG`, `dbg_pass` from `std.inc`, `selfcheck.inc`, `testutils.inc`, and `symtable.inc`; integration role is simulator validation of interrupt masking, nested-interrupt setup, and pipeline/control-flow interaction, with risks around NOP-count timing, Bug-217/icache workarounds, and the branch/interrupt window around the short jumps.
