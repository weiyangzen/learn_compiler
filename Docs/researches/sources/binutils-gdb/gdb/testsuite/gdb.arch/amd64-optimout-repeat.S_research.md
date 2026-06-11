# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-optimout-repeat.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-optimout-repeat.S`
Pregenerated optimized assembly with DWARF for a case where a large struct variable `v` is optimized out into a piecewise constant location description. Functionally `main` just returns 0, but `.debug_info` encodes `v` as `DW_OP_lit0`, `DW_OP_piece 4`, `DW_OP_piece 0x400`. Integration role is testing GDB’s repeated handling of optimized-out / piecewise variables rather than executable behavior. Study note: the interesting payload is the DIE for `v`, not the machine code.
