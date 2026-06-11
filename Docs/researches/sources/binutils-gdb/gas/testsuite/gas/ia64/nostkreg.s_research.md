# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/nostkreg.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/nostkreg.s`
Tests named stacked/rotating register syntax: pre-`regstk` references to `in00`/`loc96`, then `.regstk 2, 6, 2, 8` and `.rotr in0I[2], loc1L[2], out2O[2]`, followed by indexed uses of those aliases. `_start` ends with `br.ret.sptk rp`, making this a parser/name-resolution test for stacked-register notation. Risk is mostly around alias expansion and register-window configuration.
