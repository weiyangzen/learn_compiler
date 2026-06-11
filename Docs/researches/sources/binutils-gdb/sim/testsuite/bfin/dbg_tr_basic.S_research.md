# Research: sources/binutils-gdb/sim/testsuite/bfin/dbg_tr_basic.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/dbg_tr_basic.S`
This is a basic supervisor-mode trace-buffer power/enable test. The file pads `.text` with `.space` so exact PC values line up, toggles `TBUFCTL` through off/on combinations, executes short jumps with intentionally killed instructions, then reads exact `TBUFSTAT`/`TBUF` entries to confirm only the powered+enabled interval produced trace data. Study note: the fixed golden PCs (`0x2d2`, `0x2c0`) mean source layout is part of the test contract.
