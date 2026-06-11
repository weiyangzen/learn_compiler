# Research: sources/binutils-gdb/sim/testsuite/aarch64/fminnm.s

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/fminnm.s`
Purpose: tests FP min/max-number instructions `fminnm` and `fmaxnm` for scalar single and double precision.

Important symbols/configuration:
- Covers ordinary numeric comparisons and infinities.
- Uses `fdiv` by zero to manufacture infinities.

Dependencies:
- Requires IEEE-ish infinity behavior and min/max-number semantics.

Integration role:
- Regression for FP min/max instructions distinct from plain compare/select flow.

Risks:
- Does not cover NaN-specific “number” behavior, which is the main semantic distinction of `*nm`.
- One double-precision check appears asymmetric (`fminnm d1, d0, d1` followed by `fcmp d0, d0`), so the oracle is weaker there.

Study notes:
- Worth pairing with implementation review because NaN behavior is not exercised.
