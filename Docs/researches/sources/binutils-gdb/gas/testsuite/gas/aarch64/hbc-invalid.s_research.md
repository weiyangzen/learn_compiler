# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/hbc-invalid.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/hbc-invalid.s`
Negative architecture-gating test showing `bc.eq` is rejected under `.arch armv8.7-a` and even `armv8.7-a+mops`. Its role is preventing accidental enablement of HBC before the right architecture/feature flag.
