# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rrppmm.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rrppmm.s`
- Purpose/integration: Dual-result packed-lane test for `+/+` and `-/-` emitted together from one source pair under `amod0`. It combines the packed add/add and subtract/subtract families in the same instruction stream.
- Notables/risks/study notes: This is structurally similar to `rrpmmp` but with symmetric lane operations, making it useful as a control when diagnosing mixed-lane bugs. Later blocks add status modifiers and saturation-sensitive cases, so it is not just a plain arithmetic smoke test.
