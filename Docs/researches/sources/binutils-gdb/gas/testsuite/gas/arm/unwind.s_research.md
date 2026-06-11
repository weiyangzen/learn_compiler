# Research: sources/binutils-gdb/gas/testsuite/gas/arm/unwind.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/unwind.s`
Compact EHABI/unwind annotation corpus using `.fnstart`, `.save`, `.movsp`, `.pad`, `.setfp`, `.personality`, and `.handlerdata` across ARM and Thumb functions, including iwMMXt register saves. Its integration role is unwind-table generation rather than executable semantics; risks are directive-to-unwind mapping bugs.
