# Research: sources/binutils-gdb/gas/testsuite/gas/mips/ld.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/ld.s`
Purpose: exhaustive macro-expansion test for “doubleword memory access” forms under several aliases, with `ld` conditionally remapped to `sd`, `l.d`, `s.d`, `ldc1`, or `sdc1` via `ifdef`s. Key symbols are macro `ld`, macro `data`, `r4`/`$f4`, `data_label`, extern/common symbols, and the `forward` switch; integration role is broad coverage of immediate ranges, symbolic addends, base+offset forms, and forward-defined data, with risk around relocation selection, small-data handling, and ISA/FPU-specific macro rewriting.
