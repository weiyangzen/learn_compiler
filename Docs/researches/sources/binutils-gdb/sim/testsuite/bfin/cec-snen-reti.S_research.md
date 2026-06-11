# Research: sources/binutils-gdb/sim/testsuite/bfin/cec-snen-reti.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/cec-snen-reti.S`
This is the `SNEN`-enabled counterpart to `cec-no-snen-reti.S`. `_ivg11` expects `RETI` bit 0 to be set only on self-nested entries, recursively self-raises a few times, and `_ivg13` later checks that a manually LSB-set `RETI` is respected so execution returns into the same handler level. Integration role: privilege/nesting correctness for the self-nesting path, with the counter `R7` acting as the observable nesting depth.
