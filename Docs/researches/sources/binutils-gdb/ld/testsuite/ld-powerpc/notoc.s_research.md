# Research: sources/binutils-gdb/ld/testsuite/ld-powerpc/notoc.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/notoc.s`
Large ELFv2/notoc matrix: functions `f1/g1` use `@notoc` calls; `f2/g2` are normal TOC functions calling both notoc and TOC variants; `_start` has CFI and self-branch. Purpose is stub generation and notoc interworking. Study which calls require stubs.
