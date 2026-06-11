# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/pie3.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/pie3.s`
Purpose: weak undefined `foo` referenced with `leaq foo(%rip), %rax`. Integration role is PIE handling of weak references with RIP-relative address computation. Study point: linker may resolve undefined weak to zero-ish semantics through relocation choice.
