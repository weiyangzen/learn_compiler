# Research: sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-b-plt.s

Source group: `group-000499-222dd1198ac6`
Grouped report: `Docs/researches/groups/group-000499-222dd1198ac6_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-b-plt.s`
Purpose: tiny layout crafted so a `b.w bar(PLT)` lands at a Cortex-A8 erratum-sensitive offset. Integration: checks whether PLT-directed branches receive the erratum workaround.
