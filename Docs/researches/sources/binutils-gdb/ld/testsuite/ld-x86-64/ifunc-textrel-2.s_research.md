# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/ifunc-textrel-2.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/ifunc-textrel-2.s`
Purpose: near-duplicate of file 1 but `ptr` contains `foo` directly instead of `selector`. Integration role is control case distinguishing IFUNC relocation from plain function relocation in data. Risk/study note: comparing 1 vs 2 isolates IFUNC-specific textrel behavior.
