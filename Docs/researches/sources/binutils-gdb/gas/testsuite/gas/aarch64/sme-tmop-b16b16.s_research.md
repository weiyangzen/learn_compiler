# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop-b16b16.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop-b16b16.s`
Positive tests for BF16 `tmopa` tile-multiply forms accumulating into `za?.h`. `bftmopa` is exercised over ZA bank selection, tuple base/end registers, broadcast source register choices, and lane indices like `z20[0]` / `z20[3]`. Dependency is the SME tile-op grammar with tuple + scalar + indexed lane operands; the notable risk area is lane-index and allowed source register range validation.
