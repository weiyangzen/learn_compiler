# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zcd.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcd.s`
Purpose: positive coverage for `Zcd` compressed double-precision load/store forms. Symbols/config: `target`; comment states scope clearly, then tests `fld`/`fsd` alongside `c.fld`, `c.fldsp`, `c.fsd`, `c.fsdsp`. Dependencies/integration: requires floating-point D support plus compressed-double extension handling. Risks/study: narrow by design; good reference for stack/non-stack encoding split.
