# Research: sources/binutils-gdb/gas/testsuite/gas/arm/sp-usage-thumb2-relax.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/sp-usage-thumb2-relax.s`
Thumb-2 relaxation/validation test that uses `sp` in `add.w`, `sub.w`, `addw`, `subw`, logical ops, and `smla*` macros. It checks that instruction selection/relaxation does not “helpfully” turn invalid `sp` uses into something else.
