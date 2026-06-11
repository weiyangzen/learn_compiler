# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/arc-dbnz.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arc-dbnz.S`
ARC fixture for decrement-and-branch instruction behavior. `main` exercises `dbnz`, `dbnz.d`, and multiple labels (`dbnz1`..`dbnz4`) with comments documenting expected `r0` values after decrement and delay-slot execution. No external dependencies. Integration role is validating GDB’s understanding of `dbnz` control flow and delay-slot state updates. Study note: comments define the oracle more than the final `mov r0,0`.
