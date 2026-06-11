# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vand-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vand-bad.s`
Reject-list for `vand` in both vector-vector and immediate forms, mostly about illegal IT conditioning and bad immediates/types. The immediate cases are especially ABI-relevant because they encode through restricted modified-immediate patterns.
