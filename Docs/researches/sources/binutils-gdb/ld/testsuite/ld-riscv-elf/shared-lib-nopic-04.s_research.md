# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/shared-lib-nopic-04.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/shared-lib-nopic-04.s`
Purpose: combines `call foo_default` and `jal foo_default` under `.option nopic` to compare the two call expansion styles when the target is locally defined and global. Important symbols: `foo_default` and its plain `nop; ret` body. Integration role: exercises both long-call pseudo handling and raw direct call relocation in one file. Risk: linker behavior may differ between the macro-expanded `call` sequence and direct `jal`.
