# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-22-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-22-invalid.s`
Negative tests for `fclamp`, `sclamp`, `uclamp` grouped-destination forms, rejecting bad destination tuple lengths, wrong element sizes, and misaligned or non-contiguous tuples. It focuses on grouped destination validation rather than arithmetic behavior. Study note: clamp mnemonics use simpler syntax, so invalid coverage is mostly about tuple-shape legality.
