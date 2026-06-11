# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/c-lui-2.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/c-lui-2.s`
Code begins with `lui/addi` to `foo`, then large skip so `foo` lands near compressed-immediate limits. Purpose is C-extension relaxation of `lui` sequences with distance-sensitive constants.
