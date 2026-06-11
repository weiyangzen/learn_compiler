# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_mix.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_mix.s`
Purpose: broad DSP32 ALU smoke test mixing scalar and packed adds/subtracts, saturating and nonsaturating modes, dual-halfword ops, `MAX/MIN/ABS`, rounding modes, accumulator moves, and accumulator arithmetic. Symbols/config: important modifiers include `(NS)`, `(S)`, `(SCO)`, `(CO)`, `(RND12)`, `(RND20)`, `(RND)`, `(V)`, and accumulator returns like `R4 = ( A0 += A1 )`. Dependencies/integration: this is one of the highest-value integration files because it crosses many DSP32 ALU subfeatures in one flow. Risks/study notes: because it mixes flag-affecting and non-flag operations, a failure may come from earlier state corruption; study in smaller chunks if debugging.
