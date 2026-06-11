# Research: sources/binutils-gdb/sim/testsuite/or1k/ext.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/ext.S`
- Purpose/config: targeted test for byte/halfword/word extension instructions `l.extbs/extbz/exths/exthz/extws/extwz`. It validates both preserved low bits and expected high-bit fill behavior.
- Key symbols/deps/integration/risks: local macros `CHECK_EXT`, `CHECK_MOVE`, and the `CHECK_HIGH*` wrappers encode the validation strategy and branch to `ext_fail` on mismatch. Integration role is sign/zero-extension correctness; risk is only shallow on control flow, but very clear for data-path debugging.
