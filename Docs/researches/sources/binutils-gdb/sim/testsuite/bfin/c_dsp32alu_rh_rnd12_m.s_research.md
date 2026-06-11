# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rh_rnd12_m.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rh_rnd12_m.s`
Purpose: tests halfword subtraction with the `(RND12)` rounding modifier across many source configurations and some chained custom sequences. Symbols/config: the signature form is `Rn.H = Ra - Rb (RND12)`, often saturating to `0x7fff`/`0x8000` in the checked results. Dependencies/integration: variant-specific regression for rounded halfword arithmetic. Risks/study notes: rounding plus halfword extraction makes this one of the less intuitive ALU files; it is best treated as a golden-output reference.
