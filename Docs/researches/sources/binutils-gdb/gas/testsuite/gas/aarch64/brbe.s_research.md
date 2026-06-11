# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/brbe.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/brbe.s`
Positive BRBE sysreg coverage with both read-only (`mrs`) banks and writable control/injection registers (`msr`). It integrates as feature-table plus access-mode validation, and its risk is mostly completeness/readability due to the large explicit register bank listing.
