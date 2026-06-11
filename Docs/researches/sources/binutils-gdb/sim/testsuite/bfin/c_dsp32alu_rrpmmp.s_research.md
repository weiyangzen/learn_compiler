# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rrpmmp.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rrpmmp.s`
- Purpose/integration: Tests paired packed-lane operations `+/-, -/+` in one instruction line, producing two different packed results from the same sources under `amod0`. This is a denser version of the packed arithmetic tests that stresses dual-result encoding.
- Notables/risks/study notes: Every line computes both a `+|-` and a `-|+` form, so it simultaneously checks lane polarity and paired writeback timing. Failures here can come from either packed arithmetic semantics or incorrect operand latching between the two outputs.
