# Research: sources/binutils-gdb/gold/testsuite/arm_bl_out_of_range.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_bl_out_of_range.s`
Like the previous file, but the padding/alignment forces `bl` targets just out of range so the linker must insert veneers/stubs. Important details are `.align 8` for predictable stub addresses and the section split; risk is architecture/address brittleness by design.
