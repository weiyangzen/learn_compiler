# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/undefined.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/undefined.s`
Purpose: object with real code `function` that jumps to undefined symbol `this_function_is_not_defined`, plus hand-written DWARF2 debug info, frame info, pubnames, and aranges. Integration role is testing linker behavior when unresolved code symbols coexist with valid debug/unwind metadata. Risk/study note: the undefined reference should not corrupt associated debug relocations.
