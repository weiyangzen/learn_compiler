# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_maxmax.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_maxmax.s`
Purpose: `MAX (V)` variant coverage, where comparisons act on halfword/packed semantics rather than plain 32-bit signed order. Symbols/config: every op uses `(V)`, and expected values often combine halves from different operands. Dependencies/integration: variant-specific regression critical for packed DSP compare instructions. Risks/study notes: outputs are less intuitive than plain `MAX`; study alongside `max.s` to see the semantic shift.
