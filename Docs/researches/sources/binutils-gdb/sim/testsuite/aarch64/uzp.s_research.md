# Research: sources/binutils-gdb/sim/testsuite/aarch64/uzp.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/uzp.s`
Purpose: Tests `uzp1` and `uzp2` unzip operations across byte, halfword, word, and doubleword vector shapes. Key items: `input1`, `input2`, golden tables `zl*` and `zu*`, and compare logic using `v2.d[]`; depends on `testutils.inc`. Integration role: validates shuffle/permutation semantics in AdvSIMD. Risks/study notes: this file is a useful lane-layout reference because expected outputs are materialized explicitly.
