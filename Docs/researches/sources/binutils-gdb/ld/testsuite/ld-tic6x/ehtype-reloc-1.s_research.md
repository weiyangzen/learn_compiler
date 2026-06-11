# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/ehtype-reloc-1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/ehtype-reloc-1.s`
C6x EH type relocation test. `_start` emits `.ehtype s1` and `.ehtype s2`, while data symbol `s2` is defined locally; `s1` remains undefined. Integration checks linker handling of exception-type metadata relocations for defined and undefined symbols. Risk/study: `.ehtype` is ABI metadata, not executable code.
