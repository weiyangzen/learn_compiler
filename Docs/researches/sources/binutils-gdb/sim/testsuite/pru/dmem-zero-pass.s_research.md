# Research: sources/binutils-gdb/sim/testsuite/pru/dmem-zero-pass.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/pru/dmem-zero-pass.s`
Purpose: checks that a PRU DMEM read from address `0` succeeds under default simulator settings. It is minimal: `ldi r1, 0`, `lbbo &r2, r1, 0, 4`, then `pass`, relying entirely on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/pru/testutils.inc). Study note: this pairs with the trap variant to document that null-deref behavior is configuration-driven, not architectural in the test itself.
