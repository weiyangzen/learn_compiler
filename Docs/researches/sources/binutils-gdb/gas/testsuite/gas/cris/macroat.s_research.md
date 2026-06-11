# Research: sources/binutils-gdb/gas/testsuite/gas/cris/macroat.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/macroat.s`
Purpose: macro-local label test showing `\@` performs macro-unique token replacement and does not split lines. Macro `test_h_gr` emits `beq test_gr\@` and a matching label. Study note: important for hygienic macro expansion in target assembly.
