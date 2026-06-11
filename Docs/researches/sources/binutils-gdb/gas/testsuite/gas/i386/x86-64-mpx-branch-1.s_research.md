# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-mpx-branch-1.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-mpx-branch-1.s`
Purpose: positive MPX BND prefix coverage on branches and calls. Important items: `bnd call/jmp/jb`, direct and local labels, explicit `data16 rex.w`, and PLT references. Integration role: control-transfer plus MPX prefix encoding. Risks/study notes: useful for how BND composes with branch target kinds.
