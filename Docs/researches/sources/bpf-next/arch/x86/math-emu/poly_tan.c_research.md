# Research: sources/bpf-next/arch/x86/math-emu/poly_tan.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/poly_tan.c`
- Purpose: Polynomial tangent approximation, including inversion around `pi/4` and correction for the finite `pi/2` approximation.
- Important symbols: `poly_tan()`, odd/even coefficient tables, `twothirds`.
- Dependencies/integration: Uses `Xsig` polynomial evaluation, division, normalization, and writes the final positive result into `st(0)`.
- Risks/study notes: The algorithm computes either `tan(x)` directly or `1/tan(pi/2-x)` depending on range. The explicit fix-up path after inversion is the subtle part to study.
