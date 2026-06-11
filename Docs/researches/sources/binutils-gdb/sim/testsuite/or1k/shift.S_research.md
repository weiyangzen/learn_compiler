# Research: sources/binutils-gdb/sim/testsuite/or1k/shift.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/shift.S`
- Purpose/config: comprehensive shift regression for `l.sll/slli`, `l.sra/srai`, and `l.srl/srli`, including masking of large shift counts and signed vs unsigned right-shift behavior. It also asserts that carry/overflow stay clear after shifts.
- Key symbols/deps/integration/risks: local `TEST_SHIFT`/`TEST_SHIFT_I` use `CHECK_CARRY_AND_OVERFLOW_NOT_SET`; `SPR_SR_OVE` is set globally to ensure shifts do not falsely raise exceptions. This is strong bit-manipulation coverage and a good study companion to `ror.S`.
