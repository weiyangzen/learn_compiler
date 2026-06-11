# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-12-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-12-invalid.s`
Negative coverage for widening multiply-accumulate/subtract families such as `bfmlal`, rejecting bad ZA slice ranges, wrong lane indices, wrong tuple lengths, width mismatches, and illegal `vgx` modifiers. It covers scalar source, tuple source, and tuple-tuple forms. Study note: the invalid set effectively documents the exact admissible slice syntax (`w8, 0:1`) for these two-lane accumulators.
