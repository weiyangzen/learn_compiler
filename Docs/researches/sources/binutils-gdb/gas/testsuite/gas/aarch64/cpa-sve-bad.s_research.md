# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/cpa-sve-bad.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/cpa-sve-bad.s`
Negative CPA+SVE coverage for `addpt/subpt/madpt/mlapt`, using wrong element widths, mismatched predicates, wrong register classes, and illegal `movprfx` combinations. It is especially valuable because MOVPRFX interaction is easy to mishandle in assemblers.
