# Research: sources/binutils-gdb/ld/testsuite/ld-powerpc/pcrelopt.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/pcrelopt.s`
Huge matrix of `pld sym@got@pcrel` followed by many loads/stores with `R_PPC64_PCREL_OPT` annotations, including offset/label variations and cases that should and should not optimize. Purpose is exhaustive pcrel GOT-indirect-to-relative optimization coverage. Study comments: they explain intended transformation rules.
