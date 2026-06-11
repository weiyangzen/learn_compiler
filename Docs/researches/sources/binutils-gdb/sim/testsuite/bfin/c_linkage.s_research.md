# Research: sources/binutils-gdb/sim/testsuite/bfin/c_linkage.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_linkage.s`
Minimal stack-frame semantics test for `LINK`/`UNLINK`. It seeds `RETS`, `FP`, and `SP`, calls `SUBR`, clobbers `SP`, then uses `UNLINK` to prove old `FP`, old `RETS`, and stack position are restored; `R6` confirms the call really reached `SUBR`. This integrates as a core ABI/control-flow correctness test, and the main risk is misunderstanding that `UNLINK` restores `RETS` as well as frame state.
