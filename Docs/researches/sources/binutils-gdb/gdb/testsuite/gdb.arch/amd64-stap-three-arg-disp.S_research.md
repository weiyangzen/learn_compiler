# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-three-arg-disp.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-three-arg-disp.S`
Compiler-generated assembly with embedded `.note.stapsdt` note whose probe argument string was customized to `-4@-4(%rbp,%eax,0)`. Important pieces are label `990` for the probe site, the note payload, and the explicit `.stapsdt.base` comdat definition. Integration role is testing three-argument displacement parsing in stap notes. Study note: runtime code is trivial; the note section string is the artifact under test.
