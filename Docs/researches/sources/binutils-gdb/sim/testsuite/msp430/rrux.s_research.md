# Research: sources/binutils-gdb/sim/testsuite/msp430/rrux.s

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/msp430/rrux.s`
- Purpose/config: verifies `rrux.w` behavior, specifically that it acts like `rrc` with the ZC bit semantics overriding a pre-set carry. Expected transformed value is `16 -> 8`.
- Key symbols/deps/integration/risks: uses `setc` to make the edge case observable. This is a narrow semantic regression for a synthesized/derived instruction path.
