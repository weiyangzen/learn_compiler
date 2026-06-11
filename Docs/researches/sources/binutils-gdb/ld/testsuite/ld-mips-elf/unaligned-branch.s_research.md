# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-branch.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-branch.s`
Dense branch-alignment testcase: `b`, `beqzc`, and `bc` target labels `bar0..bar4`, presumably at differing alignments elsewhere. Purpose is detecting linker handling of unaligned branch targets/relaxation. Risk: ISA-specific alignment constraints.
