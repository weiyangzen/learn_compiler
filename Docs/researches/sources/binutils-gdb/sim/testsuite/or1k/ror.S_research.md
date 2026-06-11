# Research: sources/binutils-gdb/sim/testsuite/or1k/ror.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/ror.S`
- Purpose/config: exercises `l.ror` and `l.rori` with zero, common shift counts, and oversized counts to confirm masking behavior. Results are printed directly rather than asserted in-file.
- Key symbols/deps/integration/risks: local `TEST_ROR`/`TEST_RORI` macros only report; the expected values live in the `.exp`-style output directives. Integration role is rotate semantics and shift-count masking; risk is that failures are caught by harness diffing, not by local control flow.
