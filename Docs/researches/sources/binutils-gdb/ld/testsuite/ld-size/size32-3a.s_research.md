# Research: sources/binutils-gdb/ld/testsuite/ld-size/size32-3a.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size32-3a.s`
32-bit hidden-symbol size relocation producer. It declares common `xxx` and emits `.long xxx@SIZE`. Integration is completed by another file marking `xxx` hidden. Risk/study: hidden visibility can alter whether the relocation remains dynamic in a shared object.
