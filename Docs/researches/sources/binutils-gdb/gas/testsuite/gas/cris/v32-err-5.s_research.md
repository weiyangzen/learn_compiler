# Research: sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-5.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-5.s`
Purpose: common-subset flag filtering under `--march=common_v10_v32`, rejecting both v32-only and pre-v10-only flags while keeping common ones (`z`, `X`, `c`, `V`, `n`, `i`). Study note: tests the intersection semantics, not either full ISA.
