# Research: sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-1.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-1.s`
Dense control-flow layout test with `je` and `jmp` around lots of filler instructions and a fallthrough label `.L_2/.L_3`. It is clearly designed to stress branch-alignment heuristics and relaxation near conditional branches; risk is extreme sensitivity to exact instruction sizes and any change in alignment policy.
