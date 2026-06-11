# Research: sources/binutils-gdb/sim/testsuite/aarch64/ldnr.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/ldnr.s`
Purpose: AArch64 simulator test for `ld1r`/`ld2r`/`ld3r`/`ld4r` load-and-replicate structure instructions across no-offset, post-index immediate, and post-index register addressing. Key items: `input`, `input2`, vector registers `v0`-`v9`, reductions via `addv`/`addp`, and scalar compares against expected sums; dependency is `.include "testutils.inc"` for `start/pass/fail`. Integration role: ISA correctness coverage for AdvSIMD structured loads and writeback. Risks/study notes: checks rely on reduction identities rather than raw lane dumps, so debugging failures means tracing both load layout and later reductions; there is an unused `addv b9, v9.8b` result path, but it is never compared.
