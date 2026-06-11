# Research: sources/binutils-gdb/sim/testsuite/bfin/cec-raise-reti.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/cec-raise-reti.S`
Purpose: ensure `RETI` captures the correct return PC when an interrupt becomes active through different mechanisms. The staged EVT chain (`evt14 -> evt9 -> evt8 -> evt7 -> evt6`) raises interrupts via plain `RAISE`, after early nesting enable, under `cli/sti`, and with manual `IMASK` manipulation, checking each handler sees the saved PC in `RETI`. The file is very pipeline-sensitive; the self-loop in `evt7` is there specifically to avoid false advance past a fail label before the IVG fires.
