# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-noret.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-noret.S`
Pregenerated optimized assembly/DWARF for a tailcall chain involving a `noreturn` callee. `noret` calls `abort`, `mayret` conditionally calls `noret`, `tailcall` is just `jmp mayret`, and `main` calls `tailcall(1)`; DWARF includes ordinary and tail call-site DIEs plus entry-value locations for parameters. Integration role is testing that GDB handles tailcalls correctly even when one path never returns. Risk is mixed control-flow: `mayret` has both `ret` and nonreturning call paths, so call-site interpretation must follow the correct edge.
