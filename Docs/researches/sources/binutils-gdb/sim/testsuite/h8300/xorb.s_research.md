# Research: sources/binutils-gdb/sim/testsuite/h8300/xorb.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/xorb.s`
- Purpose: tests `xor.b` on register and H8SX memory destinations plus `xorc` on `ccr` and `exr`.
- Important symbols/configuration: `pre_byte`, `byte_dest`, `post_byte` observe auto-index addressing; `xorc_imm8_ccr` and `xorc_imm8_exr` validate bit toggling in control registers.
- Dependencies/integration: depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc); mixes ordinary ALU tests with control-register instruction coverage.
- Risks: several memory-result expectations look inconsistent across sequential tests because `byte_dest` is not always restored; comments sometimes say “or” instead of “xor”. Register-only CCR checks are omitted.
- Study notes: the `xorc` sections are the most robust part: they explicitly toggle each exposed control bit and re-read via `stc`.
