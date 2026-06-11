# Research: sources/binutils-gdb/sim/testsuite/aarch64/cmtst.s

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/cmtst.s`
Purpose: tests AArch64 vector `cmtst` across byte, halfword, word, and doubleword element widths.

Important symbols/configuration:
- Builds comparison pairs with `rev64` and lane shuffles.
- Checks both full-mask results (`-1`/`0`) and horizontal sums of all-ones/all-zeros lane outputs.

Dependencies:
- Requires correct compare-mask materialization and vector lane reinterpretation.

Integration role:
- Covers vector compare-on-common-set-bits semantics, including varying element widths.

Risks:
- As with other vector tests, aggregate sums are lossy as an oracle.
- Uses manually constructed expectations that are less self-explanatory than scalar flag tests.

Study notes:
- The `.2d` case explicitly checks per-lane all-ones vs zero rather than only using `addv`.
