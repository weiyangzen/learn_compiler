# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/shlib-app-1r.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/shlib-app-1r.s`
Reduced variant of the previous application test, omitting the explicit `$DPR_GOT` immediate materializations and weak-object block. Purpose is a simpler relocation surface for comparison. Integration still covers `callp`, direct branches, near-data access, and GOT loads. Study note: comparing this with `shlib-app-1.s` isolates immediate GOT relocations.
