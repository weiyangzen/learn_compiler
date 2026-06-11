# Research: sources/binutils-gdb/sim/testsuite/bfin/se_rets_hazard.s

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_rets_hazard.s`
Purpose: compact call/return hazard test centered on `RETS` updates immediately before `RTS`. It checks that software-written return addresses take effect cleanly across nested subroutine flow.

Important symbols/configuration: `START` loads `SUB1` into `RETS` and executes `RTS`; `SUB1` then pushes `MID1` through `RETS = [SP++]` and returns again. `MID1` verifies `R6` stayed zero, calls `MID2`, and `MID2` writes `END` into `RETS`, performs a small `LINK`/`UNLINK` frame sequence around `I0`, then returns. Failure sentinels write `0xBAD*` into `R6/R7` if bad control flow re-enters the wrong block.

Dependencies: minimal `testutils.inc` harness and macros like `loadsym`, `CHECKREG`, and `pass`. There is no operating-environment scaffold here, so this is closer to a pure instruction-semantics test.

Integration role: validates RETS forwarding and stack-pop hazards in plain call/return control flow, independent of interrupts or exceptions. It is also relevant to assembler correctness because it uses several legal ways of materializing and transferring return addresses.

Risks: only `R6` and `R7` are checked, so some subtler return-stack corruption would not be caught. The file assumes the assembler macro `loadsym` produces correct code addresses without explicit relocation discussion.

Study notes: `SUB1` is the critical case: it writes `RETS` from a stack pop and immediately executes `RTS`, which is the exact hazard under test.
