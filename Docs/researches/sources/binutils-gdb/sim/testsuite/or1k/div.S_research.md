# Research: sources/binutils-gdb/sim/testsuite/or1k/div.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/div.S`
- Purpose/config: tests signed `l.div` and unsigned `l.divu`, including rounding cases, divide-by-zero flags, and range exceptions under `SPR_SR_OVE`. Like other OR1K arithmetic tests, it patches trapping instructions to `l.nop`.
- Key symbols/deps/integration/risks: uses `TEST_INST_I32_I32` and explicit exception-vector setup. Division-by-zero semantics are a key integration contract here: signed divide sets overflow, unsigned divide sets carry; study note is that exception behavior is simulator-specific and encoded in the helper/report stream.
