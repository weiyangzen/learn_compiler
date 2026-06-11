# Research: sources/binutils-gdb/sim/testsuite/bfin/se_excpt_ssstep.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_excpt_ssstep.S`
Purpose: checks exception priority between explicit `EXCPT` instructions and supervisor single-step. The bootstrap enables single-step with `SYSCFG = 1`, `BEGIN` executes five normal instructions, `EXCPT 15`, five more instructions, then `EXCPT 3`; `XHANDLE` counts single-step events in `R5`, counts the explicit `EXCPT 15` in `R4`, and disables single-step on the final non-`0x10` exception. The assertions `CHECKREG(r4, 1)` and `CHECKREG(r5, 14)` are the key outputs; risk/study point is that the test assumes exact event counts from instruction-by-instruction stepping around exceptions.
