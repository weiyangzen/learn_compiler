# Research: sources/binutils-gdb/sim/testsuite/pru/loop-reg.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/pru/loop-reg.s`
Purpose: same control-flow test as `loop-imm.s`, but the trip count comes from register `r28`. Dependencies and integration are identical except it adds register-source decoding coverage for `loop`. Study note: compare with `loop-zero.s` to understand zero-count semantics.
