# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_abs.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_abs.s`
Purpose: DREG unary `ABS` coverage over direct and transitive use cases, including a second block that applies `ABS` to values loaded from other registers. Symbols/config: `Rn = ABS Rm` only; no flag checks. Dependencies/integration: basic datapath regression for non-`(V)` absolute value semantics. Risks/study notes: this is a value-only oracle; compare with `absabs.s` for packed/variant behavior.
