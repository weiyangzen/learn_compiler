# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/mec-invalid.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mec-invalid.s`
Negative MEC test under `.arch armv9.2-a`, checking that `mecidr_el2` is read-only and rejects `msr`. This is a very targeted system-register access validation.
