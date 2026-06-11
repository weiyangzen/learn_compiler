# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8-ras-1_1.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8-ras-1_1.s`
Positive RAS 1.1 sysreg coverage showing that newer RAS registers are accepted even under generic `.arch armv8-a`, then also under `.arch armv8-a+ras`. Important configuration is the comment explaining intentional generic-arch permissiveness; it integrates as a policy test for accepted register names versus architecture string, with risk that assembler behavior may diverge from stricter architectural expectations.
