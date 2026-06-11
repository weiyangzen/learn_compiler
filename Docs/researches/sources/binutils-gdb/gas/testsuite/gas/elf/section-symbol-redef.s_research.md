# Research: sources/binutils-gdb/gas/testsuite/gas/elf/section-symbol-redef.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/elf/section-symbol-redef.s`
Purpose: simpler section-symbol redefinition test where symbol `x` is first equated to `u`, referenced with `.dc.a x`, then a section named `x` is opened and referenced again. Study note: parser/symbol table must distinguish section name from prior symbol.
