# Research: sources/binutils-gdb/sim/testsuite/h8300/mul.s

Source group: `group-000662-dbbe3d1d868d`
Grouped report: `Docs/researches/groups/group-000662-dbbe3d1d868d_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/mul.s`
This file validates multiply-family instructions across CPU generations: H8SX-only `muls`/`mulu`/`muls/u`/`mulu/u` plus immediate forms, `mulxs`/`mulxu` on non-plain-H8 targets, and shared unsigned byte multiply coverage. Important symbols are the `sim_cpu` gates and the chosen operand patterns in `r1`/`er1` and `r2`/`er2`, which distinguish signed, unsigned, and `/u` semantics through expected low-result behavior and CCR state. Integration is straightforward through `testutils.inc`; risks are that coverage is register-only, boundary overflow cases are sparse, and many expectations are coupled to macro-initialized register contents.
