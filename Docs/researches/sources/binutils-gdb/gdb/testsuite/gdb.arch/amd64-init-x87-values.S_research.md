# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-init-x87-values.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-init-x87-values.S`
Bare assembly used to sample x87 state before and after first x87 instructions. `_start` and `main` are both labels, with `fwait` and `fld1` separated by `nop`s to create distinct stop points. No external dependencies; integration role is testing GDB’s initial x87 control/status register reporting before the inferior has used x87. Study note: the `nop` staging is the real test scaffold.
