# Research: sources/binutils-gdb/sim/testsuite/or1k/find.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/find.S`
- Purpose/config: exercises `l.ff1` and `l.fl1` over a small operand set to verify least/most-significant one-bit search semantics. Output prints operand/result pairs with blank-line separators.
- Key symbols/deps/integration/risks: local `TEST_FIND` wraps reporting and execution; depends on the standard OR1K environment. Coverage is concise and readable, but limited to a handful of patterns and does not explore undefined/high-latency corner cases.
