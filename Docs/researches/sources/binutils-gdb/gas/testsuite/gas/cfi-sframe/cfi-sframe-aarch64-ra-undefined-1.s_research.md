# Research: sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-aarch64-ra-undefined-1.s

Source group: `group-000222-0d4e57bd08f1`
Grouped report: `Docs/researches/groups/group-000222-0d4e57bd08f1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-aarch64-ra-undefined-1.s`
AArch64 SFrame edge case where the return-address register becomes undefined via `.cfi_undefined 30`. It checks that RA-tracking transitions are handled sanely during epilogue modeling.
