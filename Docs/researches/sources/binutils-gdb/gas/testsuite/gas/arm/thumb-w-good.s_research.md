# Research: sources/binutils-gdb/gas/testsuite/gas/arm/thumb-w-good.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb-w-good.s`
Positive counterpart showing legal `.w` usage across changing architectures: `bl.w` on `armv4t`, `mrs.w` on `armv6-m`, and wide `push/pop` on `armv6t2`. It checks that `.w` validity depends on both mnemonic and current architecture.
