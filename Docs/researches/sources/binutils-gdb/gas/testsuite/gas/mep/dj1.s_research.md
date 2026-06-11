# Research: sources/binutils-gdb/gas/testsuite/gas/mep/dj1.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mep/dj1.s`
MeP torture test for edge-value encodings: exhaustive register aliases, boundary displacements, `%sdaoff`/`%tpoff` relocations, immediate min/max values, branch ranges, control registers, coprocessor forms, and many operand permutations. It serves as a dense encoder/reloc regression suite complementary to `allinsn.s`, but with much more emphasis on numeric limits. Risk is sheer size; study it by instruction class and boundary theme rather than linearly.
