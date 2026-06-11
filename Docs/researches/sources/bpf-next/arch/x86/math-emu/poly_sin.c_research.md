# Research: sources/bpf-next/arch/x86/math-emu/poly_sin.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/poly_sin.c`
- Purpose: Polynomial approximations for sine and cosine on reduced ranges.
- Important symbols: `poly_sine()`, `poly_cos()`, separate high/low coefficient tables for different argument regions, and explicit pi/2 fix-up logic.
- Dependencies/integration: Consumes `Xsig` arithmetic and writes results back to `st(0)` as `TAG_Valid`.
- Risks/study notes: Both functions split by argument magnitude and use special compensation for the finite pi/2 approximation. Internal error checks under `PARANOID` verify range invariants after reconstruction.
