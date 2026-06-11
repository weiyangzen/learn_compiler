# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_byteop2.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_byteop2.s`
Purpose: verifies `BYTEOP2P` in its rounding and top/low-half modes: `(RNDL)`, `(RNDH)`, `(TL)`, `(TH)`, plus `(R)` reversed forms. Symbols/config: outputs are arranged so lane placement differences are visible in checked constants. Dependencies/integration: another byte-lane SIMD-style ALU regression. Risks/study notes: modifiers are the important study target here; the same source tuple produces intentionally different packing positions.
