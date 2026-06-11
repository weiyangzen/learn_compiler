# Research: sources/binutils-gdb/gas/testsuite/gas/arm/reloc-fdpic.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/reloc-fdpic.s`
Exercises FDPIC-specific relocations with `.word myfunc(GOTFUNCDESC)`, `(...GOTOFFFUNCDESC)`, and `(...FUNCDESC)`, then defines `myfunc`. This is pure relocation-syntax coverage for function descriptor ABIs; risk is relocation parser/assembler emission mismatch rather than code generation.
