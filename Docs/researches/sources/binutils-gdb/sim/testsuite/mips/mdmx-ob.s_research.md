# Research: sources/binutils-gdb/sim/testsuite/mips/mdmx-ob.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/mdmx-ob.s`
- Purpose: large generic MDMX `.ob` packed-byte regression covering non-accumulator ops, accumulator ops, rounding/scaling, condition-code comparisons, and conditional picks.
- Important symbols/configuration: uses many macros from `utils-mdmx.inc`: vector loaders/checkers, accumulator checkers, and FCC helpers. Sections are organized by operation families and operand styles (`v`, `ev`, `cv`).
- Dependencies/integration: depends on MIPS harness and MDMX utility include; exercises FPU/vector state, accumulator state, FCC bits, and constant/element addressing semantics.
- Risks: this is dense and stateful; failures may come from packing, signed-vs-unsigned interpretation, accumulator lane layout, or FCC handling. Many checks assume exact saturation/rounding rules.
- Study notes: best file here for understanding how binutils-gdb sim tests complex SIMD-style extensions: lots of explicit golden vectors, helper macros, and per-op `writemsg` checkpoints.
