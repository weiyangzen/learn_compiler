# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-call36-exe.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-call36-exe.s`
Purpose: Exercises `call36` relaxation in executable mode across symbol bindings/visibilities. Important symbols/config: local/global/weak defined and undefined targets, `.hidden` on selected symbols. Integration/risk/study: comments encode expected PLT vs direct outcomes; this is a matrix for non-shared linking.
