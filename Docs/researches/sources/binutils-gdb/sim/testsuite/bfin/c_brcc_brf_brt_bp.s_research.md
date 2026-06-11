# Research: sources/binutils-gdb/sim/testsuite/bfin/c_brcc_brf_brt_bp.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_brf_brt_bp.s`
Purpose: Mixed true/false predicted-branch regression using real comparison `CC = R4 < R5`. Key items: alternating `IF CC` and `IF !CC` branches with `BP`, ensuring only the intended path executes. Integration role: combined brf/brt predicted branch coverage. Risks/study notes: uses nontrivial `CC` source, unlike the toggle-only tests.
