## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_nest_ppm_1.S`
Purpose: Blackfin simulator sequencer test for nested `LSETUP` behavior when both loop counters are programmed back-to-back inside `IGV15_ISR`. The reset path is the standard operating-environment harness: zero registers, install EVTs, enable all interrupts, `RAISE 15`, then return to `USER_CODE`.

Important symbols/configuration: `IGV15_ISR` is the real test body. It sets `P0=5`, `P1=4`, then emits seven loop forms, repeatedly programming `LC0` and `LC1` with identical `(start,end)` pairs and varying loop body length and pushed register ranges (`(R7:5)` then `(R7:4)`). `USER_CODE` only executes `dbg_pass`, so success means the ISR sequence completed without trapping or hanging.

Dependencies: heavy macro use from `test.h`, `testutils.inc`, `std.inc`, `selfcheck.inc`, `symtable.inc`, and `mmrs.inc`; uses EVT/IMASK MMR symbols and stack labels emitted by the harness. Data sections only provide minimal memory anchors and stacks.

Integration role: this is a pure simulator/CPU-model conformance test for nested hardware loop setup semantics under interrupt dispatch. It exercises loop register programming rather than algorithmic results.

Risks: there are no `CHECKREG` assertions on final register or stack contents, so regressions may only surface as control-flow failures, exceptions, or deadlock. The double `LSETUP` pattern also depends on exact Blackfin write/overwrite timing for `LC0`/`LC1`.

Study notes: compare with `se_loop_nest_ppm_2.S`; this file uses the same loop start/end for both loop registers, making it the simpler nested-loop overwrite case.

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_nest_ppm_2.S`
Purpose: variant of the nested hardware-loop test that stresses partial-overlap and degenerate-loop endpoints for both `LC0` and `LC1`. The boot/EVT scaffold matches the other operating-environment BFIN tests.

Important symbols/configuration: `IGV15_ISR` sets `P0=5`, `P1=3` and then programs loop pairs like `LSETUP(l1s,l1e) LC0=P0` immediately followed by `LSETUP(l1e,l1e) LC0=P1`, and later the same pattern for `LC1` in `m*` blocks. That means the second `LSETUP` collapses the active loop to a one-instruction or endpoint-only form, explicitly checking replacement semantics rather than true nesting.

Dependencies: same harness and macro includes as the prior file; uses EVT table installation plus `RAISE 15` to enter the test ISR. Stacks and small data regions are only setup support.

Integration role: sequencer regression test for how a later `LSETUP` targeting the same loop register overrides an earlier programmed loop, including endpoint-equals-start/end cases. The paired `l*` and `m*` sequences ensure both loop engines are covered.

Risks: like other loop PPM tests, it asserts success only implicitly via non-failure and `dbg_pass`; no state validation is performed. Some unusual constructions, such as programming the loop with `(end,end)`, are easy to simulate incorrectly if the model mishandles zero/one-instruction loops.

Study notes: this file is most useful for studying precedence rules between successive `LSETUP` writes to the same loop register, especially when the replacement start/end differs from the original.

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_ppm.S`
Purpose: base test for Blackfin loop setup pipelining on both loop engines without nested replacement tricks. It validates that a range of `LSETUP` forms execute in an interrupt handler and return cleanly.

Important symbols/configuration: `IGV15_ISR` programs `P0=5` and runs `l0`..`l6` using `LC0`/`LC1`, then `m0`..`m6` using `LC1`. Each successive loop body adds more arithmetic before the loop-closing store, ending with the longest bodies that mutate `R5`, `R6`, `R7`, and `R4`. Reset raises IVG15, then `USER_CODE` is just a pass stub.

Dependencies: same `std.inc`/`selfcheck.inc`/`symtable.inc`/`mmrs.inc` harness and EVT setup macros as neighboring tests. Uses push-to-stack instructions as observable loop-closing work.

Integration role: baseline sequencer test covering progressively larger loop bodies and both hardware loop counters. It serves as the reference case for later variants that add hazards or overwrite scenarios.

Risks: again, no explicit postconditions beyond “did not break execution.” Because stacks are tiny (`STACKSIZE=0x10`) yet the ISR repeatedly pushes register groups, the test is intentionally stressing semantics more than safe stack accounting.

Study notes: `l6` switches from `LC0` to `LC1`, so the file also checks that the second loop engine works with the same body shape used earlier for the first.

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_ppm_1.S`
Purpose: extension of `se_loop_ppm.S` that adds independent instructions immediately after each `LSETUP`, testing whether loop setup coexists correctly with nearby arithmetic in the pipeline. It still runs through IVG15 under the standard operating harness.

Important symbols/configuration: each `LSETUP` is followed by `R0 += 1; R4 += 3; R5 += 5;` before the loop body label. The actual loop forms mirror the base test, covering both `LC0` and `LC1` and multiple body sizes. `USER_CODE` again only calls `dbg_pass`.

Dependencies: same macro/includes and EVT/MMR bootstrap as the other loop PPM files. Register initialization to zero is important here because the test mutates many GPRs without later explicit reset.

Integration role: simulator hazard test for loop setup plus adjacent ALU instructions, likely targeting dispatch/writeback timing around `LSETUP`. It broadens the base loop coverage into a more pipeline-sensitive case.

Risks: lack of `CHECKREG` means the arithmetic instructions are only useful if they trigger a control-flow bug. Because the added instructions are before loop labels, a bad simulator could silently execute them the wrong number of times unless it also breaks control flow.

Study notes: compare directly against `se_loop_ppm.S`; the only substantive difference is the extra instruction trio after every loop setup, which isolates a scheduling hazard.

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_ppm_int.S`
Purpose: interrupt-context test for loop setup plus `CSYNC`, specifically checking whether loop state survives synchronization points and still terminates correctly. Unlike the IVG15-based files above, the main loop bodies execute in `USER_CODE`.

Important symbols/configuration: reset installs handlers, enables interrupts, performs `CSYNC`, sets `RETI=USER_CODE`, and enters directly. `USER_CODE` programs short `LC0` and `LC1` loops (`l0`, `l3`, `m0`, `m3`) with `CSYNC` placed between setup and loop completion, then finishes with `dbg_pass`. `IGV15_ISR` is inert here.

Dependencies: same test harness includes plus MMR symbols. Success depends on correct `CSYNC` semantics and correct loop register state across synchronization.

Integration role: tests the interaction between sequencer loop machinery and pipeline synchronization rather than interrupt dispatch. It complements the ISR-based loop tests by moving the hazard into normal execution.

Risks: only four loop shapes are covered, and no explicit register checks verify trip counts. Mis-implemented `CSYNC` that does not fully serialize loop setup may surface only as hangs or skipped pass/fail flow.

Study notes: this is the cleanest file here for studying “loop setup + barrier” behavior because the body is short and the relevant hazard points are obvious.

## `sources/binutils-gdb/sim/testsuite/bfin/se_lsetup_kill.S`
Purpose: focused sequencer test for killing active `LSETUP` loops via exceptions at different pipeline stages. The main program deliberately raises `EXCPT 0x5` around and inside loops to see whether loop state is discarded correctly.

Important symbols/configuration: `IGV15_ISR` is trivial; the actual test is all in `USER_CODE`. It first emits “Loop 0/Loop 1 (Kill Lsetup in WB)” cases where `EXCPT 0x5` immediately precedes `LSETUP` bodies for both `LC0` and `LC1`. It then emits a much larger matrix (`N*` for `LC0`, `O*` for `LC1`) where `LCx` is set to `P1=0xa`, the code detects the last iteration via `R0 = LCx` and `CC = R0 == 1`, and injects `EXCPT 0x5` at different positions before the loop bottom.

Dependencies: standard harness/macros plus exception support from the operating environment. The test relies on the default exception path (`EXC_ISR: RTX`) and on initialized loop registers/counters.

Integration role: regression coverage for precise loop cancellation semantics on exception entry, including writeback-stage kills and last-iteration corner cases for both loop counters. It is broader than the simple PPM loop files and targets exact sequencer state transitions.

Risks: no explicit checking of final register totals or exception counts; success is inferred from forward progress. Because many paths depend on last-iteration detection using `LCx`, a simulator that mishandles visible loop-counter timing could silently misbehave unless it derails control flow.

Study notes: the `N*`/`O*` families are effectively a pipeline-stage matrix; each extra instruction before `EXCPT 0x5` shifts where the kill occurs relative to the loop bottom.

## `sources/binutils-gdb/sim/testsuite/bfin/se_misaligned_fetch.S`
Purpose: exception test for instruction fetch from a misaligned address. It verifies that a misaligned indirect jump produces `EXCAUSE 0x2A` and that the exception handler can repair `RETX`.

Important symbols/configuration: `BEGIN` loads `P1=TARGET`, adds 1 to force odd alignment, and executes `JUMP (P1)`. `XHANDLE` saves state, extracts `EXCAUSE` from `SEQSTAT`, checks for `0x2A`, clears bit 0 of `P1`, writes the aligned address back to `RETX`, and sets `R5=-1` as the success flag. `END` asserts `CHECKREG(r5, 0xFFFFFFFF)` before `dbg_pass`.

Dependencies: uses `gen_int.inc` for interrupt-table setup, `selfcheck.inc` for assertions, and the explicit EVT constants in this file rather than `mmrs.inc`. It also depends on user/supervisor entry logic via `RTI`.

Integration role: targeted simulator correctness test for misaligned fetch exception generation and restart behavior. It exercises both fault classification and handler-based recovery.

Risks: if the simulator raises a different exception first, the handler takes the wrong path and the test may falsely pass via the comment-marked infinite-loop behavior. The test only covers an odd-address jump, not broader misaligned fetch sources.

Study notes: `BITCLR(r7, 0)` is the critical recovery step; it documents the expected architectural fixup for resuming after misaligned fetch.

## `sources/binutils-gdb/sim/testsuite/bfin/se_more_ret_haz.S`
Purpose: hazard test for return instructions following explicit moves/pops into return-address system registers. It checks `RTN`, `RTX`, and `RTI` redirection behavior through event handlers.

Important symbols/configuration: main code raises NMI (`RAISE 2`), then `EXCPT 5`, then hardware error (`RAISE 5`), and after each expects the instruction immediately after the event not to execute (`CHECKREG(r2, 0)`). The handlers write target labels into `RETN`, `RETX`, and `RETI` by pushing `R1` to the stack and popping into the return register just before the return instruction. `HWHANDLE` routes directly to `END`.

Dependencies: depends on `gen_int.inc`/EVT bootstrap, `CHECKREG`, and supervisor-mode startup (`JUMP STARTSUP`). The explicit `[--SP]=RETI` in `BEGIN` enables interrupt nesting in supervisor mode.

Integration role: validates precise timing of return-address register updates when the return instruction follows a move/pop sequence closely. This is a classic simulator hazard case because the write and control transfer are adjacent.

Risks: the file only checks that the post-event “BAD” write to `R2.L` is skipped; it does not validate every handler side effect. The test assumes event delivery order and write visibility exactly match hardware.

Study notes: the stack-pop form (`RETN = [SP++]`, etc.) is the key hazard stimulus; that is what distinguishes this from simpler return-redirection tests.

## `sources/binutils-gdb/sim/testsuite/bfin/se_mv2lp.S`
Purpose: loop-register mutation test that writes `LT0/LB0/LT1/LB1` inside active loop bodies to see whether loop hardware tolerates or reacts correctly to self-modification of loop bounds. It uses the standard reset/IVG15/user-code scaffold.

Important symbols/configuration: `USER_CODE` initializes `P0=5`, builds addresses for `L0T/L0B`, `L1T/L1B`, etc., then executes four loops. In `L0` and `L1`, it increments the loaded label addresses and writes them into `LTx/LBx` mid-loop; in `L2` and `L3`, it decrements the bottom address (`R1 += -2`) before storing it into `LBx`, creating more aggressive boundary changes. No `CHECKREG` follows; the test passes if execution reaches `dbg_pass`.

Dependencies: includes `mmrs.inc` and `symtable.inc` so label-to-address materialization via `LD32_LABEL` works. Data sections are mostly dummy memory and small stacks.

Integration role: simulator stress test for architecturally awkward loop-register writes during loop execution. It complements `LSETUP` tests by targeting manual `LT/LB` register updates.

Risks: final loop counts are not asserted, so only gross control-flow failures are caught. Mid-loop boundary mutation is exactly the sort of area where hardware/simulator behavior can be underspecified or implementation-defined.

Study notes: `L0/L1` mutate loop ends forward, while `L2/L3` mutate the bottom backward; that split is the important design of this file.

## `sources/binutils-gdb/sim/testsuite/bfin/se_oneins_zoff.S`
Purpose: test one-instruction zero-offset hardware loops for both `LC0` and `LC1`, with varying instruction spacing before each `LSETUP`. It checks that `LSETUP(start,start)` forms work repeatedly.

Important symbols/configuration: `USER_CODE` loads words from a fixed data block via `P2`, then emits `LSETUP(LnT,LnT) LC0=P0` and `LSETUP(MnT,MnT) LC1=P0` where each loop body is exactly one `Rn += 5`. The inserted `NOP`s before successive setups vary the pipeline distance to the prior load.

Dependencies: simpler include set than most operating tests (`std.inc`, `selfcheck.inc`) but still uses explicit EVT/MMR constants and the full interrupt harness. The memory sections pin both data and stack to concrete addresses.

Integration role: specialized sequencer test for zero-offset loop encoding/execution, likely targeting corner cases where top and bottom are identical. It also lightly probes load-to-loop-setup timing.

Risks: there are no post-loop `CHECKREG` assertions, so wrong trip counts may go unnoticed unless they disrupt control flow. The file depends on correctly translated section-placement directives, and the comments warn about manual translation around `.space`.

Study notes: this is the simplest place in the set to study `LSETUP(x,x)` semantics; the loop body is intentionally minimal.

## `sources/binutils-gdb/sim/testsuite/bfin/se_popkill.S`
Purpose: exception test for “killed” pops into privileged system registers during writeback. The IVG15 handler performs a long series of `EXCPT n; SYSREG = [SP++]` patterns to ensure faulting writes do not commit incorrectly.

Important symbols/configuration: reset additionally programs a data CPLB using `WR_MMR(DCPLB_DATA0/DCPLB_ADDR0/DMEM_CONTROL, DATA_ADDR_n, ...)`, then raises IVG15. `IGV15_ISR` seeds many sysregs from `R7`, then for each target sysreg (`ASTAT`, `RETS`, `LC0`, `LT0`, `LB0`, `LC1`, `LB1`, `LT1`, `CYCLES`, `CYCLES2`, `SYSCFG`, `RETI`, `RETX`, `RETN`, `RETE`) triggers an exception immediately before popping from the stack into that register. `EXC_ISR` advances `RETX` by 8 to skip the faulting sequence.

Dependencies: relies on `mmrs.inc`/`symtable.inc` for CPLB constants and memory-symbol data values, plus the standard operating test harness. The memory sections place stack and backing data in separate test memory regions.

Integration role: high-value simulator conformance test for exception kill semantics on privileged register writes and stack-pop destination hazards. It also touches CPLB/MMR support because data memory translation is enabled before the test runs.

Risks: there are no explicit `CHECKREG` validations of surviving sysreg contents. The test assumes the exception offset fixup (`RETX += 8`) matches each faulting instruction bundle size; a decode-width mismatch would derail flow.

Study notes: the CPLB setup is not incidental; it ensures the stack/data accesses happen under configured data-memory protection state while the pop-kill cases run.

## `sources/binutils-gdb/sim/testsuite/bfin/se_regmv_usp_sysreg.S`
Purpose: direct register-move test from `USP` to many system registers, plus a small sanity sweep of legal moves to/from `USP`. This file is much smaller than the interrupt harness-based tests and runs as a straight-line self-check.

Important symbols/configuration: each block loads a distinctive 32-bit constant into `R0`, writes `USP = R0`, moves `USP` into a target sysreg (`ASTAT`, `RETS`, `LC0`, `LT0`, `LB0`, `LC1`, `LT1`, `LB1`, `CYCLES2`, `CYCLES`, `SEQSTAT`, `SYSCFG`, `RETI`, `RETX`, `RETN`, `RETE`), then reads back into `R1`. Many targets are validated with `CHECKREG`; `CYCLES2` is deliberately written before `CYCLES`, and its readback is delayed due to a documented ordering “KLUDGE”. The closing block writes `USP` from many GPR/P-reg/accumulator sources and reads `USP` into accumulator halves to smoke-test assembler acceptance and simulator decode.

Dependencies: only `selfcheck.inc`, `std.inc`, and `symtable.inc` are included; there is no explicit EVT setup in the visible chunk. The test depends on assembler support for the USP/sysreg move encodings.

Integration role: ABI/binary-tooling relevant register-move coverage for special-register transfer instructions, especially those not commonly used in normal code generation. It is valuable for both simulator execution and assembler/disassembler round-trip confidence.

Risks: some moves are not checked, likely because the destination register semantics are not stable or readable in a useful way (`ASTAT`, `SEQSTAT`, `SYSCFG`). Cycle counter behavior is explicitly special-cased, so timing-sensitive implementations may still diverge.

Study notes: the comments around `CYCLES2`/`CYCLES` are the main clue that these encodings have nontrivial ordering behavior and should not be treated like ordinary sysreg moves.

## `sources/binutils-gdb/sim/testsuite/bfin/se_rets_hazard.s`
Purpose: compact call/return hazard test centered on `RETS` updates immediately before `RTS`. It checks that software-written return addresses take effect cleanly across nested subroutine flow.

Important symbols/configuration: `START` loads `SUB1` into `RETS` and executes `RTS`; `SUB1` then pushes `MID1` through `RETS = [SP++]` and returns again. `MID1` verifies `R6` stayed zero, calls `MID2`, and `MID2` writes `END` into `RETS`, performs a small `LINK`/`UNLINK` frame sequence around `I0`, then returns. Failure sentinels write `0xBAD*` into `R6/R7` if bad control flow re-enters the wrong block.

Dependencies: minimal `testutils.inc` harness and macros like `loadsym`, `CHECKREG`, and `pass`. There is no operating-environment scaffold here, so this is closer to a pure instruction-semantics test.

Integration role: validates RETS forwarding and stack-pop hazards in plain call/return control flow, independent of interrupts or exceptions. It is also relevant to assembler correctness because it uses several legal ways of materializing and transferring return addresses.

Risks: only `R6` and `R7` are checked, so some subtler return-stack corruption would not be caught. The file assumes the assembler macro `loadsym` produces correct code addresses without explicit relocation discussion.

Study notes: `SUB1` is the critical case: it writes `RETS` from a stack pop and immediately executes `RTS`, which is the exact hazard under test.

## `sources/binutils-gdb/sim/testsuite/bfin/se_rts_rti.S`
Purpose: negative-hazard test for return instructions placed after interrupt/exception returns inside handlers. The setup primes `RETS=USER_CODE`, raises many events, and expects the handler `RTI`/`RTN`/`RTX` to win over trailing `RTS` instructions.

Important symbols/configuration: reset writes every EVT entry, sets `RETS` to `USER_CODE`, raises events 2 and 5 through 15, then enters `USER_CODE` via `RTI`. Each handler has the pattern `RTI/RTN/RTX; NOP; NOP; RTS;` and should return using the first return instruction, never falling through to `RTS`. `USER_CODE` executes `EXCPT 0x5` then passes.

Dependencies: standard operating harness and MMR symbols. The event storm before `USER_CODE` ensures all handler variants are exercised.

Integration role: sequencer correctness test for control-transfer termination: once a return-from-event instruction executes, later instructions in the handler bundle/path must not affect control flow. This is useful for simulator pipeline flush behavior.

Risks: success is purely “reached pass,” with no handler-specific counters. If some events were masked or never taken, the lack of direct assertions would hide that.

Study notes: the file is less about the explicit `EXCPT 0x5` in `USER_CODE` and more about the impossible-looking `RTI ... RTS` tail sequences in every handler.

## `sources/binutils-gdb/sim/testsuite/bfin/se_ssstep_dagprotviol.S`
Purpose: priority test between supervisor single-step exceptions and DAG protection violations. It ensures both are observed, with the faulting memory access classified as DAG protection violation while single-step still counts across the instruction stream.

Important symbols/configuration: boot enables single-step by writing `SYSCFG=1`. `BEGIN` executes a few `I* += 2` increments, then `R7 = [P0]` where `P0` still points at an MMR, intentionally causing DAG protection violation, followed by `EXCPT 2` to disable single-step. `XHANDLE` distinguishes `EXCAUSE 0x02` (disable single-step), `0x10` (single step, increments `R5`), and `0x23` (DAG protection violation, increments `R4` and bumps `RETX` by 2). Final checks assert `R5 == 7` and `R4 == 1`.

Dependencies: `gen_int.inc`, `mmrs.inc`, and the full EVT bootstrap are required. The test relies on correct supervisor/user stack setup and on `P0` still referencing MMR space from initialization.

Integration role: good combined exception-priority regression for the simulator’s sequencer, especially where trace/single-step and memory-protection faults overlap. It also tests exception restart by skipping the offending load.

Risks: the expected single-step count is very specific to instruction sequencing; pipeline differences or undocumented hardware nuances could change it. Because the handler is multi-purpose, wrong `EXCAUSE` decoding would derail several checks at once.

Study notes: `R7 = [P0]` is the only intentional illegal memory access; everything else exists to position and count single-step exceptions around it.

## `sources/binutils-gdb/sim/testsuite/bfin/se_ssync.S`
Purpose: very small serialization test for `SSYNC` after multiple MMR writes. It verifies that register reads after `SSYNC` observe the new MMR values.

Important symbols/configuration: six EVT registers (`EVT5`..`EVT10`) are loaded into `P0`..`P5`, then written with distinct constants. After `SSYNC`, the code reads them back in reverse order into `R7`..`R2` and checks every value with `CHECKREG`.

Dependencies: only `selfcheck.inc`, `std.inc`, `mmrs.inc`, and `symtable.inc`; there is no custom event harness because the test is just direct MMR access plus assertions. It depends on assembler support for `LD32` constants and memory-mapped register symbols.

Integration role: direct barrier/serialization test for the simulator’s MMR write pipeline. It is also useful for toolchain validation because the code is simple and its expected behavior is unambiguous.

Risks: coverage is narrow: it checks visibility after `SSYNC`, not ordering among mixed reads/writes or interaction with interrupts. It also writes EVT slots, so a broader environment would need to isolate this from real event usage.

Study notes: this is the clearest “single feature, single assertion” file in the set; if `SSYNC` handling regresses, this one should fail deterministically.

## `sources/binutils-gdb/sim/testsuite/bfin/se_stall_if2.S`
Purpose: pipeline/fetch stall test around `RTI`, short branches, and load placement inside `IGV15_ISR`. It appears designed to catch IF/EX stage interaction bugs rather than architectural data results.

Important symbols/configuration: reset sets up data CPLBs explicitly with concrete values, raises IVG15, and enters the ISR. `IGV15_ISR` loads from `0x00f00100`, branches with `JUMP.S lab1`, later sets `P0` to `0x00f00200`, executes `RTI`, then places a load and another short jump immediately after the `RTI` before a final `RTI`. `USER_CODE` just passes.

Dependencies: full operating harness plus CPLB/MMR macros; the data sections place words exactly at `0x00F00100` and `0x00F00200` for the ISR loads. Correct short-branch and return decoding is essential.

Integration role: simulator microarchitectural regression for instruction-fetch stall and control-transfer flushing, especially involving branch-in-EX1 comments and instructions after `RTI`. The concrete data memory setup ensures the loads themselves are valid so control behavior is the focus.

Risks: no explicit data/result checks; silent misexecution is possible if it still reaches `dbg_pass`. The dual `RTI` structure and post-`RTI` instructions imply sensitivity to undocumented hardware timing quirks.

Study notes: the comments “Branch in EX1” are the main clue to intent; this file is about branch/return pipeline staging more than about exception semantics.

## `sources/binutils-gdb/sim/testsuite/bfin/se_undefinedinstruction1.S`
Purpose: exhaustive supervisor-mode test for many 16-bit undefined-instruction holes. It intentionally executes a long list of raw `.dw` encodings and counts how many raise undefined-instruction exceptions.

Important symbols/configuration: `BEGIN` pushes `RETI` for supervisor interrupt enable, then emits hundreds of `.dw` values representing illegal 16-bit opcodes. `XHANDLE` checks `EXCAUSE 0x21`, increments `R5`, advances `RETX` by 2 to skip the bad halfword, and returns via `RTX`. Final validation expects `R5 == 830`.

Dependencies: `gen_int.inc`, `mmrs.inc`, `selfcheck.inc`, and the full EVT bootstrap. Correct exception restart semantics are as important as correct opcode classification because the handler must step over every bad halfword.

Integration role: instruction-decoder coverage test for the simulator and possibly for binutils-generated binaries that embed raw opcode words. It gives broad evidence that reserved 16-bit holes trap as expected.

Risks: the file itself documents at least one hardware discrepancy (`0x27` comment), so exact counts may vary across implementations. The huge raw-opcode table is fragile: a bad restart address or word alignment bug can desynchronize the remainder of the test.

Study notes: this is a decoder sweep, not a semantic program; the important thing is the exception count and the handler’s `RETX += 2` discipline.

## `sources/binutils-gdb/sim/testsuite/bfin/se_undefinedinstruction2.S`
Purpose: second undefined-instruction sweep covering 16-bit special cases and some combinations that may raise either `EXCAUSE 0x21` or `0x22`. It also verifies precise progression through the raw opcode stream by tracking the expected next address in `R4`.

Important symbols/configuration: `STARTSUP` seeds `R4 = BEGIN`, and the exception handler increments `R4` by 2 on each trap, then compares it to `RETX`; mismatch triggers `dbg_fail`. `XHANDLE` accepts both undefined-instruction (`0x21`) and illegal-instruction-combination (`0x22`) causes, advances `RETX` by 2, and increments `R5`. The huge `.dw` table is heavily annotated with `#if 0` and `.ifndef BFIN_HW` blocks documenting encodings hardware accepts even if documentation suggests otherwise; expected counts differ between simulator and hardware (`2651 - 507` vs `2651 - 524`).

Dependencies: same bootstrap as `se_undefinedinstruction1.S`, plus conditional assembly on `BFIN_HW`. The lean handler is intentionally destructive to make this large sweep run faster.

Integration role: deeper decoder conformance matrix for edge-case special encodings, with explicit accommodation for hardware/simulator divergence. It is especially relevant for binary-tooling research because the raw table encodes many reserved-but-near-valid forms.

Risks: the file deliberately bakes in hardware quirks and conditional expectations, so portability across Blackfin variants is limited. Because the handler is optimized and skips state saves, any unexpected nested event or side effect will corrupt the test quickly.

Study notes: `R4` as a shadow PC is the best detail here; unlike the first undefined-instruction test, this one also asserts the handler is stepping through the table at exactly the right halfword cadence.
