# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/weak-undef-static-pie.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/weak-undef-static-pie.s`
Purpose: Static-PIE variant of weak undefined PC-relative tests. Important symbols/config: `.weak undef`, same `la.pcrel` and `pcaddi` patterns as above but without `.hidden`. Integration/risk/study: distinguishes static PIE semantics for unresolved weak references from hidden cases.
