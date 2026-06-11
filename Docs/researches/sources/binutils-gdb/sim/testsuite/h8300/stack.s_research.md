# Research: sources/binutils-gdb/sim/testsuite/h8300/stack.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/stack.s`
- Purpose: stack/control-flow validation for H8 push/pop, `bsr`, `jsr`, `trapa`, and H8SX `rts/l`, checking both data movement and architectural side effects.
- Important symbols/configuration: `stack`/`stacktop` fixture is sized differently for 16-bit `h8300` vs 32-bit variants; sections `push_w/pop_w`, `push_l/pop_l`, `_bsr`, `_jsr`, `_trapa`, `_rtsl`; `trap_handler` and `rtsl*_func` are local helpers.
- Dependencies/integration: requires [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc). Integrates simulator memory/stack behavior, subroutine return linkage, exception entry/return (`rte`), and H8SX multi-register return-restore encoding.
- Risks: several `r7` checks for plain `h8300` are marked `FIXME`, so 16-bit SP validation is incomplete. Trap test writes a handler address directly to vector `@0x2c`, which assumes simulator vector layout.
- Study notes: useful file for ABI-adjacent behavior. `rts/l` tests specifically show register-save convention encoded in the instruction itself, not just generic `rts`.
