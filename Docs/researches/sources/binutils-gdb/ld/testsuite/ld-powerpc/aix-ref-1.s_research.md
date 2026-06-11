# Research: sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-ref-1.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-ref-1.s`
Many PR csects with TOC loads and `.ref` edges (`foo2` refs `foo4,foo6`; `foo5` refs `foo3`; `foo1` trailer refs `foo2`). Purpose is AIX `.ref`-driven reachability/GC. Study how TOC/data root `stuff` interacts.
