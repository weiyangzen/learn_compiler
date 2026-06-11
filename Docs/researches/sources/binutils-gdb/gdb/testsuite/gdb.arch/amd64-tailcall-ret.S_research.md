# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-ret.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-ret.S`
Pregenerated assembly/DWARF for a simpler returning tailcall: `f` is optimized into `jmp g`, `main` calls `f` twice, then writes `v = 3`. DWARF models the `f -> g` edge as a GNU tail call and `main` has two ordinary call-site DIEs for the two `f` calls. Integration role is verifying frame/call-site behavior for repeated sibling calls that do return. Study note: the two calls from `main` give GDB a chance to distinguish call instances.
