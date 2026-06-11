# Research: sources/binutils-gdb/ld/testsuite/ld-sh/refdbg.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/refdbg.s`
SH test for relocations embedded in debug sections. It defines `_start`, common symbol `foo`, and in `.debug_info` emits both a zero word and `.ualong foo`, forcing a debug-section symbol reference. Integration checks whether linker processes or preserves non-alloc debug relocations correctly. Risk: debug relocations can be stripped or transformed differently from loadable ones.
