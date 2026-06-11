# Research: sources/binutils-gdb/gas/testsuite/gas/arm/vfp1_t2.s

Source group: `group-000222-0d4e57bd08f1`
Grouped report: `Docs/researches/groups/group-000222-0d4e57bd08f1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp1_t2.s`
Thumb-2 mirror of `vfp1.s` with `.syntax unified` and `.thumb`; key difference is explicit `IT` blocks around conditional VFP forms. Integration role is Thumb parser/encoder coverage, especially IT-compatibility and suffix placement.
