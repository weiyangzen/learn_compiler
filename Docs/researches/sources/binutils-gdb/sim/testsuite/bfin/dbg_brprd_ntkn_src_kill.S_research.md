# Research: sources/binutils-gdb/sim/testsuite/bfin/dbg_brprd_ntkn_src_kill.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/dbg_brprd_ntkn_src_kill.S`
This is a debug/trace-buffer test for branches that are predicted but not taken and then killed at different pipeline stages. `IGV15_ISR` enables `TBUFCTL`, sets `CC = R7 == R6` false, then emits `EXCPT n` followed by 0..7 `NOP`s and `IF !CC JUMP 4 (BP)` so the branch source should be tracked even though it is squashed. Integration role: trace buffer correctness under speculative control flow; risks are high because the file assumes exact pipeline-stage labeling and uses a custom exception handler to drain `TBUF`.
