# Research: sources/binutils-gdb/sim/testsuite/aarch64/ldn_single.s

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/ldn_single.s`
Purpose: tests AArch64 single-lane structure loads `ld1`/`ld2`/`ld3`/`ld4` into selected vector lanes with different post-index modes.

Important symbols/configuration:
- Builds vectors lane-by-lane using byte/halfword/word/double forms.
- Mixes immediate and register post-increment addressing.
- Validates via `addv` totals across destination vectors.

Dependencies:
- Requires correct lane insertion semantics, element-size scaling, and structure deinterleaving.

Integration role:
- Complements `ldn_multiple.s` by covering lane-targeted structure loads rather than whole-vector structure loads.

Risks:
- Again, aggregate sums are weaker than per-lane comparisons.
- Base-register update correctness is indirect, not explicitly checked.

Study notes:
- Useful when debugging lane index decode, especially mixed-size element insertion.
