# Research: sources/binutils-gdb/gas/testsuite/gas/arm/req.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/req.s`
Comprehensive `.req`/`.unreq` alias lifecycle test: builtin alias use, alias creation/removal, attempted removal of builtin `r0`, case behavior (`foo`, `FOO`, `Foo`), and re-aliasing after deletion. It validates symbol-table cleanup and case-folding edge cases; study note: the comments document a historical stale-uppercase-alias bug.
