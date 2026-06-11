# Research: sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-bcc-plt.s

Source group: `group-000499-222dd1198ac6`
Grouped report: `Docs/researches/groups/group-000499-222dd1198ac6_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-bcc-plt.s`
Purpose: conditional PLT-branch erratum test (`beq.w bar(PLT)`) with fixed instruction offsets. Risk: expected output depends on exact address layout, so even padding edits are dangerous.
