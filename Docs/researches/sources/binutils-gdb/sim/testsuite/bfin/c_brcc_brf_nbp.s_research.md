# Research: sources/binutils-gdb/sim/testsuite/bfin/c_brcc_brf_nbp.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_brf_nbp.s`
Purpose: Non-predicted branch-on-false regression. Key items: `IF !CC JUMP` chain, deliberate bad labels, and invariant register checks. Integration role: baseline brf semantics. Risks/study notes: compare with `brf_bp.s` for prediction-only deltas.
