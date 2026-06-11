# Research: sources/binutils-gdb/sim/testsuite/bfin/c_brcc_kills_dmiss.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_kills_dmiss.s`
Purpose: Same conceptual regression as `kills_dhits.s`, but titled for data-cache miss conditions. Key items: nearly identical killed instruction coverage, with `DATA1` in a separate `.data` block. Integration role: ensures branch annul semantics do not differ across hit/miss conditions. Risks/study notes: compare with `kills_dhits.s`; visible source differences are small.
