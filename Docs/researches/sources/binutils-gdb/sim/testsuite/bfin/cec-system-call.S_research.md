# Research: sources/binutils-gdb/sim/testsuite/bfin/cec-system-call.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/cec-system-call.S`
This models a Linux-style system-call bounce between exception level 3 and IVG15. User code executes `EXCPT 0`; `_evx` confirms `RETX` points to `_next_user`, raises IVG15, and returns with `RTX`; `_evt15` then confirms `RETI` also points to `_next_user` before `RTI`ing back to user mode. Integration role: return-address correctness across stacked exception/interrupt transitions.
