# Research: sources/binutils-gdb/sim/testsuite/h8300/subw.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/subw.s`
- Purpose: verifies `sub.w` immediate/register forms across supported H8 generations, with H8SX-only 3-bit immediates.
- Important symbols/configuration: `sub_w_imm3` gated to `h8sx`; `sub_w_imm16` gated to nonzero `sim_cpu`; `sub.w.reg` is universal. Results are checked both in `r0` and, when available, in enclosing `er0`.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc). Serves as a smaller-width companion to `subl.s`.
- Risks: CCR behavior is again left as `fixme`, so this only validates data path, not flags.
- Study notes: useful for seeing how 16-bit register operations map into 32-bit extended register views on H8H/S/SX.
