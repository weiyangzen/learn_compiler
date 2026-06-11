# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-add-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-add-2.s`
Purpose: richer SCFI testcase where CFA is FP-based and SP arithmetic should be tolerated. Symbols/config: read-only object `simd_cmp_op`, function `foo` with saves of `%rbp/%r12`, SP arithmetic, memory adds, symbol adds, restore/pop/leave. Dependencies/integration: SCFI must distinguish benign SP manipulation under FP-based tracking from unsupported cases. Risks/study: comments document intended allowances and translator-only non-errors.
