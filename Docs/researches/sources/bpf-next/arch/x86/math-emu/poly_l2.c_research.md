# Research: sources/bpf-next/arch/x86/math-emu/poly_l2.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/poly_l2.c`
- Purpose: Polynomial base-2 logarithm implementation for `fyl2x` and `fyl2xp1`.
- Important symbols: `poly_l2()`, `poly_l2p1()`, internal `log2_kernel()`, and `logterms`/`leadterm`.
- Dependencies/integration: Multiplies the log result by `st(1)` via `Xsig` helpers and then rounds back into emulator registers.
- Risks/study notes: The code normalizes the argument into a narrow range before polynomial evaluation. `poly_l2p1()` has large-argument special behavior that is intentionally 80486-like rather than mathematically strict in all cases.
