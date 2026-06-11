# Research: sources/bpf-next/arch/x86/math-emu/poly_atan.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/poly_atan.c`
- Purpose: Polynomial arctangent approximation used by `fpatan`.
- Important symbols: `poly_atan()`, coefficient tables `oddnegterms`, `oddplterms`, `denomterm`, and constants `fixedpterm`, `pi_signif`.
- Dependencies/integration: Uses `Xsig` division/multiplication/polynomial helpers plus final `FPU_round()` into `st(1)`.
- Risks/study notes: The algorithm conditionally inverts and transforms the argument to improve convergence, then reconstructs the correct quadrant. Understanding `transformed` and `inverted` is the main study key.
