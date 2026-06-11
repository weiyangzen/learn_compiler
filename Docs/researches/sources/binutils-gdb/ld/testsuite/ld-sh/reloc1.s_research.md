# Research: sources/binutils-gdb/ld/testsuite/ld-sh/reloc1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/reloc1.s`
Minimal relocation test with `.word foo + 0x123` in `.data`. Important detail is the nonzero addend on an undefined symbol reference, forcing the linker to encode or diagnose that relocation flavor. Integration role is low-level SH relocation correctness. Risk/study: word-sized relocations can overflow or truncate depending on symbol placement.
