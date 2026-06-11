# Research: sources/binutils-gdb/sim/ppc/altivec_expression.h

Source group: `group-000635-96547bab9808`
Grouped report: `Docs/researches/groups/group-000635-96547bab9808_research.md`

## `sources/binutils-gdb/sim/ppc/altivec_expression.h`
Small macro helper header for PSIM Altivec semantics. `ALTIVEC_SET_CR6` computes CR field 6 from a vector result, distinguishing “all ones” and “all zeroes” cases; `ALTIVEC_SET_SAT` sets the saturation bit in `VSCR`, and `VSCR_SAT`/`VSCR_NJ` define visible control bits. It depends on surrounding macros/types like `CR_SET`, `VSCR`, and vector register layout from the Altivec register support. Risk is macro opacity and side effects: callers must pass lvalue-like vector objects and understand that CR6 behavior is encoded here, not in per-instruction code.
