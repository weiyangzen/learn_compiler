# Research: sources/binutils-gdb/sim/testsuite/bfin/se_loop_kill_dcr.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_kill_dcr.S`
Purpose: extremely broad matrix test for killing valid loop decrements (`dcr`) in loop 0 and loop 1 across WB/EX3/EX2/EX1/AC, using `EXCPT 0x5`, `CSYNC`, and `JUMP.S` as different kill sources. The labels (`L0T`…`Q4T`) encode scenario families, and each `LSETUP` is arranged so the decrement would be in a different stage when the kill happens. Dependencies are the usual supervisor/MMR scaffold; study risk is maintenance complexity, because correctness is embodied in relative instruction placement rather than explicit comments on expected register values.
