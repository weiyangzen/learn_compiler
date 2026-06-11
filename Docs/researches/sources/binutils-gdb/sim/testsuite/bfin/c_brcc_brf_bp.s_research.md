# Research: sources/binutils-gdb/sim/testsuite/bfin/c_brcc_brf_bp.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_brf_bp.s`
Purpose: Tests branch-on-false with `BP`, including cases that should and should not branch after toggling `CC`. Key items: `IF !CC JUMP ... (BP)` chain and final invariant register checks. Integration role: predicted false-branch semantics coverage. Risks/study notes: mirror this with `brt` files.
