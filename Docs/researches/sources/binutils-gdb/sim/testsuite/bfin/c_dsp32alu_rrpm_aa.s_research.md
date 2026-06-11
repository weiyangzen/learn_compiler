# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rrpm_aa.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rrpm_aa.s`
- Purpose/integration: Accumulator-sourced version of paired add/subtract, using `A0`/`A1` as sources and writing two general-register results per line. It tests the `amod1` path and accumulator-to-GPR arithmetic routing.
- Notables/risks/study notes: The second block switches to saturated `(S)` behavior, so the file covers both accumulator sourcing and saturation handling. Because `A0`/`A1` are reloaded from GPRs once per block and then reused repeatedly, any bug in accumulator snapshot timing will cascade through all checks.
