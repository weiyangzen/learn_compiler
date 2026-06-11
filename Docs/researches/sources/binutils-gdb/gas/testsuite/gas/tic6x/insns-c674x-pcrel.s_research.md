# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/insns-c674x-pcrel.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/insns-c674x-pcrel.s`
Purpose: positive relocation test for C674x PC-relative instruction forms such as `addkpc`, branches, calls, `bdec`, `bpos`, `bnop`, `callnop`, `callp`, `callret`, `ret`, and `retp`. It uses local labels `f`-`g13`, externals `ext1`-`ext3`, and register-targeted forms `(nrp)/(irp)/(a1)/(b1)`; raw `.word` blocks at `g12/g13` likely probe decoder/relocation scanning around embedded instruction words. Risks are displacement range/divisibility, predicate interaction, and distinguishing true code from raw words.
