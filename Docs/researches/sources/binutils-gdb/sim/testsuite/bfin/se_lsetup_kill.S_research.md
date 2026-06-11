# Research: sources/binutils-gdb/sim/testsuite/bfin/se_lsetup_kill.S

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_lsetup_kill.S`
Purpose: focused sequencer test for killing active `LSETUP` loops via exceptions at different pipeline stages. The main program deliberately raises `EXCPT 0x5` around and inside loops to see whether loop state is discarded correctly.

Important symbols/configuration: `IGV15_ISR` is trivial; the actual test is all in `USER_CODE`. It first emits “Loop 0/Loop 1 (Kill Lsetup in WB)” cases where `EXCPT 0x5` immediately precedes `LSETUP` bodies for both `LC0` and `LC1`. It then emits a much larger matrix (`N*` for `LC0`, `O*` for `LC1`) where `LCx` is set to `P1=0xa`, the code detects the last iteration via `R0 = LCx` and `CC = R0 == 1`, and injects `EXCPT 0x5` at different positions before the loop bottom.

Dependencies: standard harness/macros plus exception support from the operating environment. The test relies on the default exception path (`EXC_ISR: RTX`) and on initialized loop registers/counters.

Integration role: regression coverage for precise loop cancellation semantics on exception entry, including writeback-stage kills and last-iteration corner cases for both loop counters. It is broader than the simple PPM loop files and targets exact sequencer state transitions.

Risks: no explicit checking of final register totals or exception counts; success is inferred from forward progress. Because many paths depend on last-iteration detection using `LCx`, a simulator that mishandles visible loop-counter timing could silently misbehave unless it derails control flow.

Study notes: the `N*`/`O*` families are effectively a pipeline-stage matrix; each extra instruction before `EXCPT 0x5` shifts where the kill occurs relative to the loop bottom.
