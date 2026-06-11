# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/vector.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/vector.s`
Purpose: combined LSX/LASX vector acceptance mega-test. Important symbols/config: both `$vr*` and `$xr*` families, scalar-like FP compare namespaces, vector loads/stores, arithmetic, immediate forms, lane ops, and reciprocal estimate forms. Dependencies/integration: likely a broad end-to-end parser coverage file when both vector extensions are enabled. Risks/study notes: high redundancy is deliberate; treat it as a coexistence/namespace stress test.
