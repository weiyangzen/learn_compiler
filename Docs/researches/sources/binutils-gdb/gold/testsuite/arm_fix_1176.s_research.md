# Research: sources/binutils-gdb/gold/testsuite/arm_fix_1176.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_fix_1176.s`
Cross-state call case for the ARM1176 workaround: ARM function `func_to_branch_to` and Thumb `_start` calling it from `.foo`. It is intentionally minimal so the linker’s `bl` vs `blx` choice can be observed cleanly.
