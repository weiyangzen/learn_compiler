# Research: sources/binutils-gdb/gold/testsuite/aarch64_reloc_none.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/aarch64_reloc_none.s`
Creates `_start`, emits `.reloc 0, R_AARCH64_NONE, foo`, and defines executable sections `.foo` and `.bar`. Its role is to check that a no-op relocation can still express section reachability for garbage collection; the important risk is linker code incorrectly treating `R_AARCH64_NONE` as semantically irrelevant for GC roots.
