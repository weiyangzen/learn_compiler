# Research: sources/binutils-gdb/sim/v850/local.mk

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/v850/local.mk`
Purpose: build recipe for the V850 simulator. Important configuration is `AM_CPPFLAGS_%C%` forcing 32-bit target word properties, the static library/program composition, and the `igen` pipeline that generates `icache`, `idecode`, `semantics`, `model`, `support`, `itable`, `engine`, and `irun` sources from `v850.igen`/`v850.dc` using `-G gen-direct-access` and `-G gen-zero-r0`. Integration role is essential binary-tooling/build glue; risk is typical generated-source fragility and dependency on `stamp-igen` freshness.
