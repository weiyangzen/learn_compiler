## `sources/binutils-gdb/sim/testsuite/bfin/c_ptr2op_pr_shadd_1_2.s`
Purpose: validates Blackfin pointer-register shifted-add forms across `P1..P5`, `SP`, and `FP`, using patterns like `Px = ( Px + Py ) << 1/2`. Important symbols are `imm32`, `CHECKREG`, and the explicit expected post-shift values; the file depends on `testutils.inc` for harness macros and integrates as pure ALU/ptr2op coverage for the simulator. Risk/study note: results are very encoding/width sensitive because the same source register is reused immediately, so this is a good file for checking operand read-before-write behavior on pointer regs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_pushpopmultiple_dp.s`
Purpose: tests stack save/restore of mixed data-register and pointer-register groups, but issued as separate multiple-push and multiple-pop operations. Key instructions are `[ -- SP ] = ( R7:n )`, `[ -- SP ] = ( P5:n )`, and matching `( R7:n ) = [ SP ++ ]` / `( P5:n ) = [ SP ++ ]`; it depends on `testutils.inc` and uses `FP = SP` to stabilize the frame. Integration role is core stack-frame semantics for grouped register lists; study note: it checks restore order strictly, so it is useful for confirming stack layout and register ordering conventions.

## `sources/binutils-gdb/sim/testsuite/bfin/c_pushpopmultiple_dp_pair.s`
Purpose: similar to the previous file, but exercises paired mixed-group forms like `[ -- SP ] = ( R7:0, P5:1 )` and `( R7:0, P5:1 ) = [ SP ++ ]`. Important configuration is the interleaved initialization of `R*` and `P*` sets and the paired restore checks; it depends on `testutils.inc` and integrates as encoder/decoder coverage for the pair form rather than separate pushes. Risk/study note: paired forms test not just values but packing order on the stack, so failures here can indicate ABI-visible save/restore bugs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_pushpopmultiple_dreg.s`
Purpose: exhaustively checks multiple push/pop on data-register ranges `R7:0` down to `R7:7`. Important symbols are the repeated `[ -- SP ] = ( R7:n )` and `( R7:n ) = [ SP ++ ]` patterns with zeroing in between; dependencies are only `testutils.inc` macros. Integration role is basic grouped D-register preservation; study note: this is a clean baseline for stack ordering before mixed-group or sequencer-stress tests.

## `sources/binutils-gdb/sim/testsuite/bfin/c_pushpopmultiple_preg.s`
Purpose: validates grouped push/pop for pointer registers `P5:1` through `P5:5`. It relies on `testutils.inc`, initializes only pointer registers, then restores them after clearing, so it isolates pointer-stack behavior from data-register effects. Risk/study note: only `P1..P5` are covered here, so this is narrower than the mixed tests and is best read as a focused pointer-register stack-format check.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_acc_acc.s`
Purpose: tests accumulator-to-accumulator moves and subfield transfers between `A0` and `A1`, especially `.w` and `.x`. Important symbols are `A0`, `A1`, `A?.w`, `A?.x`, and the checks showing sign-extension behavior (`0xFFFFFFFF`) when `.x` is read; it depends on `testutils.inc` and integrates as accumulator move semantics coverage. Study note: the file is useful for understanding that `.w` preserves the 32-bit low part while `.x` exposes the extension/sign state, not an arbitrary upper 32-bit payload.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dag_lz_dep.s`
Purpose: checks zero-extending immediate writes `(Z)` into DAG-related registers `I*`, `B*`, `M*`, `L*`, and selected `P*`, with immediate readback into `R*`. Important configuration is `INIT_R_REGS 0` and sequences like `I0 = 0x1122 (Z); R0 = I0;`; it depends on `testutils.inc` and integrates as forward-dependency plus zero-extension coverage. Risk/study note: every expected value has a cleared upper half, so this is a direct check that `(Z)` kills stale high bits.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dr_acc_acc.s`
Purpose: broader data-register to accumulator and accumulator back-to-register coverage, including full `A0 = Rn`, `A?.w = Rn`, `A?.x = Rn`, and cross-copying between accumulators. Important symbols are `A0`, `A1`, `.w`, `.x`, and the checks that distinguish low-word payload from sign/extension state; it depends on `testutils.inc` and integrates as the main DR/ACC move semantics test. Study note: the later blocks intentionally chain accumulator subfield writes, so order matters more here than in the simpler `acc_acc` test.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dr_dep_nostall.s`
Purpose: stresses forwarding paths that should not require a stall when moving from `R*` into `R*`, `P*`, `I*`, `M*`, `L*`, `B*`, and system regs like `ASTAT`/`RETS`, then consuming results immediately. Dependencies are `testutils.inc` and visible special registers `I*`, `M*`, `L*`, `B*`, `ASTAT`, `RETS`; integration role is pipeline-hazard coverage for no-stall move classes. Risk/study note: repeated initializers like multiple `imm32 m0` or `imm32 b0` overwrite the same register and imply that some later checks depend on prior block state rather than fresh init, so read this file carefully block by block.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dr_dr.s`
Purpose: exhaustive plain data-register move coverage, broadcasting each source `R0..R7` into all data-register destinations. Important symbols are just the move chains and `CHECKREG`; it depends on `testutils.inc` and integrates as the simplest DR-to-DR semantic baseline. Study note: because every block is a full-source fanout, it is easy to compare simulator behavior against a single expected source value.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dr_imlb.s`
Purpose: tests moving every data register into all `I*`/`M*` registers and then, later, into all `L*`/`B*` registers, with readback through `R*`. Important symbols are `I0..I3`, `M0..M3`, `L0..L3`, `B0..B3`; it depends on `testutils.inc` and integrates as DR-to-address-generator/register-file coverage. Study note: this is a width-preservation test as much as a move test because all expected values remain full 32-bit patterns.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dr_pr.s`
Purpose: validates data-register to pointer-register moves for `P1`, `P2`, `P4`, `P5`, and `FP`. It depends on `testutils.inc`, uses repeated `imm32` patterns with identical fanout per source register, and integrates as DR-to-PR move coverage. Study note: `P3` and `SP` are not exercised as destinations here, so this file is a subset test rather than total PR coverage.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_imlb_dep_nostall.s`
Purpose: exercises immediate-consumption move chains among `P*`, `I*`, `M*`, `L*`, and `B*` that should forward without a stall. Important symbols are the many cross-class moves (`I0 = P0`, `B0 = M0`, `P1 = M1`, etc.) and end-of-block readback via `R*`; it depends on `testutils.inc` and integrates as no-stall hazard coverage for non-data register files. Risk/study note: several blocks intentionally reuse transformed state from earlier assignments, so the interesting property is not raw move correctness alone but whether chained forwarding preserves the latest value.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_imlb_dep_stall.s`
Purpose: complementary stall-sensitive coverage for moves between `R*` and `I/M/L/B` classes where immediate reuse can require pipeline interlocks. It depends on `testutils.inc`, uses the same register families as the no-stall file, and integrates as latency/scoreboard validation rather than just move correctness. Study note: compare this file directly with `c_regmv_imlb_dep_nostall.s`; the expected values show which paths are meant to survive immediate consumption even under tighter hazards.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_imlb_dr.s`
Purpose: exhaustive moves from `I*`, `M*`, `L*`, and `B*` into data registers, again using source fanout patterns. Important symbols are the grouped source initializations and repeated `Rn = Ix/Mx/Lx/Bx`; it depends on `testutils.inc` and integrates as the reverse-direction companion to `c_regmv_dr_imlb.s`. Study note: because every source is broadcast to many destinations, it is a good reference for checking that these register classes are all readable as plain 32-bit values.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_imlb_imlb.s`
Purpose: broad intra-family move coverage among `I`, `M`, `L`, and `B` registers, including self-moves, rotations, and cross-class copies. Important symbols are the dense reassignment sequences like `I0 = I1`, `M0 = I1`, `L0 = B1`, `B0 = L2`; it depends on `testutils.inc` and integrates as the main non-data-register move matrix test. Risk/study note: many blocks overwrite sources mid-sequence, so this file is especially sensitive to source-read timing and is useful for spotting read-after-write ordering bugs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_imlb_pr.s`
Purpose: tests moves from `I*`, `M*`, `L*`, and `B*` into pointer registers `P1..P5`, `SP`, and `FP`. Important symbols are the repeated source fanouts and the extra `R0` assignments used as a sanity check; it depends on `testutils.inc` and integrates as IM/LB-to-pointer coverage. Study note: the comment says “imlb to dr,” but the actual body is pointer-focused.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_pr_dep_nostall.s`
Purpose: checks pointer-register forwarding chains that should not stall, covering `P*` to `R*`, `I*`, `M*`, `L*`, `B*` and back from `I/M/L/B` into pointer registers. It depends on `testutils.inc` and integrates as the no-stall counterpart for pointer-class hazards. Risk/study note: like other dependency tests here, some repeated `imm32 b0` initializations mean later reads may rely on preserved earlier state, so tracing live register contents matters.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_pr_dep_stall.s`
Purpose: stall-sensitive version of pointer-register dependency coverage, with immediate consumption of `P*` results in `R`, `I/M`, and `L/B` destinations. Important configuration is `INIT_M_REGS 0`, which makes untouched `M3` state visible in checks; it depends on `testutils.inc` and integrates as scoreboard/interlock validation for the pointer register file. Study note: final expectations often reflect both move semantics and preserved zero state, so not every checked value comes from the current block’s source immediates.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_pr_dr.s`
Purpose: exhaustive pointer-register to data-register move coverage for `P1..P5`, `SP`, and `FP`. Important symbols are the repeated `R0..R7 = Px` broadcasts and `CHECKREG`; it depends on `testutils.inc` and integrates as the pointer-to-data baseline. Study note: `P0` is commented out, so the tested pointer domain is intentionally partial.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_pr_imlb.s`
Purpose: validates pointer-register moves into `I*`, `M*`, `L*`, and `B*`, then reads them back through `R*`. It depends on `testutils.inc`, uses repeated source fanout blocks for each pointer source, and integrates as PR-to-IM/LB coverage. Study note: this is structurally parallel to `c_regmv_dr_imlb.s`, which makes it a good side-by-side comparison for whether pointer sources behave identically to data sources on these destination classes.

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_pr_pr.s`
Purpose: tests pointer-register to pointer-register moves among `P1`, `P2`, `P4`, `P5`, and `FP`, including self-moves. Important symbols are the repeated reinitialization blocks before each source fanout; it depends on `testutils.inc` and integrates as the simplest pointer move baseline. Study note: the repeated full reinit makes each block independent, so this file is cleaner than the hazard-oriented pointer tests.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ac_raise_mv.S`
Purpose: operating-environment sequencer test for AC-stage interaction between `RAISE` and register moves. Important visible symbols/configuration are `# sim: --environment operating`, the boot/IVT setup via `EVT`, `EVT15`, `EVT_OVERRIDE`, handlers `EHANDLE..I15HANDLE`, and the main `RAISE 2/5/6/7/8/9` sequence mixed with `P? = R?`, `R? = P?`, and one grouped push; it depends on `test.h`, `testutils.inc`, `std.inc`, `selfcheck.inc`, `gen_int.inc`, and `symtable.inc`. Integration role is end-to-end simulator validation for event delivery plus in-flight regmove state; risk/study note: return types (`RTN`, `RTI`, `RTX`) and the explicit NOP icache workaround make this very pipeline-model specific.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ac_raise_mv_ppop.S`
Purpose: same operating-mode interrupt harness, but now AC-stage `RAISE` is combined with both register moves and grouped push/popmultiple. Important symbols are the staged saves `[ -- SP ] = ( R7:n )`, restores `( R7:n ) = [ SP ++ ]`, and handlers that increment `I*`; it integrates as mixed control-flow and stack-semantics coverage. Study note: final `I0..I3` checks show which interrupts were actually taken, so this file is useful for separating handler side effects from register restore effects.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ac_regmv_pushpop.S`
Purpose: baseline for the previous AC-stage test with the `RAISE` instructions commented out, leaving only register moves and push/popmultiple. It uses the same operating-environment harness and stack/move patterns, but final `I*` checks remain zero because no handler should run. Integration role is differential debugging: compare against the raise-enabled variants to isolate interrupt-induced state changes.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_dec_raise_pushpop.S`
Purpose: DEC-stage sequencer coverage for `RAISE` plus grouped push/popmultiple without extra regmove pressure. Important symbols are the repeated interrupt injections and the shared operating-environment boot/IVT scaffold; it depends on the same include stack as the other `.S` sequencer files. Study note: because the body is simpler than AC/EX variants, it is a good control when checking whether a bug belongs to interrupt handling or to simultaneous regmove interaction.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_brcc_mv_pop.S`
Purpose: EX1-stage test for conditional branch resolution interacting with reg moves and push/popmultiple. Important configuration is `ASTAT = 0`, then `IF !CC JUMP` / `IF CC JUMP` forms around move and pop code; it depends on the operating-environment harness but the core integration role is branch-pipeline correctness rather than interrupts. Risk/study note: comments explicitly note that `CHECKREG` cannot be skipped, so the layout of assertions is part of the test design.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_call_mv_pop.S`
Purpose: EX1-stage control-flow test using `CALL`/`RTS` around reg moves and grouped stack ops. Important symbols are `SUBR1`, `SUBR2`, `SUBR3`, which increment `I0..I2`, plus the same push/popmultiple skeleton as other sequencer tests; it integrates as call/return hazard coverage. Study note: final `I*` values are the easiest way to verify that only the intended subroutine bodies executed.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_j_mv_pop.S`
Purpose: EX1 short-jump coverage with reg moves and push/popmultiple, using `JUMP.S` to skip blocks that would otherwise mutate stack and register state. It depends on the same OS harness and integrates as the non-call, non-branch-predicate control-flow baseline. Study note: this file is especially good for spotting whether skipped instructions still commit side effects.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_raise_brcc_mv_pop.S`
Purpose: combines `RAISE` with EX1 conditional branches, reg moves, and grouped popmultiple. Important symbols are the same `IF !CC JUMP`/`IF CC JUMP` structure plus interrupt handlers mutating `I*`; it integrates as branch-plus-interrupt ordering coverage. Risk/study note: this is one of the denser control-path tests, so failures can come from either branch flush behavior or interrupt timing.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_raise_call_mv_pop.S`
Purpose: combined interrupt and subroutine-call coverage for EX1, layered on top of the move/push/pop scaffold. Important symbols are `RAISE 2/5/6/7/8/9`, `CALL`, and `SUBR1..3`; it integrates as a cross-test for event delivery and call-stack semantics. Study note: compare its final `I0..I3` values with the call-only variant to isolate added interrupt side effects.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_raise_j_mv_pop.S`
Purpose: same EX1 jump-based sequencing test as `c_seq_ex1_j_mv_pop.S`, but with interrupts inserted before the `JUMP.S` sites. It depends on the full operating-environment harness and integrates as jump-plus-interrupt interaction coverage. Risk/study note: because both `RAISE` and `JUMP.S` redirect control, this file is sensitive to exact stage ordering.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex2_brcc_mp_mv_pop.S`
Purpose: EX2 misprediction test using branch forms like `IF CC JUMP ... (BP)` with `CC` cleared so the pipeline must recover while reg moves and push/popmultiple are in flight. Important symbols are the predicted-branch `(BP)` suffix and the same move/stack skeleton; it integrates as branch-recovery coverage rather than plain branch execution. Study note: this is intentionally more brittle than the EX1 branch tests because it depends on mispredict flush timing.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex2_mmr_mvpop.S`
Purpose: EX2-stage coverage for memory-mapped register access mixed with reg moves and grouped stack operations. Important configuration is `LD32(p1, 0xFFE02034)` with comments identifying `EVT13`, plus `CSYNC` around MMR read/write ordering; it integrates as MMR visibility/timing coverage inside the operating environment. Study note: readback of `0x55552345` is the key invariant, not the ordinary register restore pattern.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex2_mmrj_mvpop.S`
Purpose: extends the previous MMR test with `JUMP.S` control-flow skips. Important symbols are the MMR address `0xFFE02034`, jump labels, and grouped stack traffic; integration role is checking that MMR side effects survive short control transfers. Risk/study note: this isolates jump interaction without also adding interrupts.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex2_raise_mmr_mvpop.S`
Purpose: combines interrupt raises with EX2 MMR accesses, reg moves, and popmultiple. Important symbols are `RAISE`, `CSYNC`, and MMR readback through `[ P1 ]`; it integrates as the interrupt-enabled counterpart of `c_seq_ex2_mmr_mvpop.S`. Study note: final `I*` values show handler execution, while `R0` retains the MMR payload.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex2_raise_mmrj_mvpop.S`
Purpose: the densest EX2 variant here, mixing `RAISE`, `CSYNC`, MMR access, `JUMP.S`, reg moves, and grouped stack traffic. It depends on the same boot/vector harness and integrates as a combined timing test for redirect, fence, and interrupt behavior. Risk/study note: any stage-order bug can surface here, so it is best used after simpler MMR and jump variants already pass.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex3_ls_brcc_mvp.S`
Purpose: EX3-stage load/store plus conditional branch plus reg move/pushpop coverage. Important symbols are `loadsym p2, DATA`, `Rn = [ P1/P2 ]`, the `DATA` section in `MEM_DATA_ADDR_1`, and branch predicates on `CC`; it integrates as late-pipeline memory-path interaction coverage. Study note: several expected values come directly from `DATA`, so this file doubles as a load-path endianness/order sanity check.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex3_ls_mmr_mvp.S`
Purpose: baseline EX3 memory-stage test that mixes loads from `DATA` with MMR reads, reg moves, and grouped popmultiple, but without extra control-flow redirection. Important symbols are `loadsym p2, DATA`, `0xFFE02034`, and the explicit `CSYNC` fences; it integrates as the non-branch baseline for EX3 load/MMR interaction. Study note: `R0` and later `R2` pick up successive `.dd` entries, so the data section is part of the observable contract.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex3_ls_mmrj_mvp.S`
Purpose: adds `JUMP.S` control transfers to the EX3 load/MMR baseline. Important symbols remain `DATA`, `0xFFE02034`, and the push/popmultiple scaffold; integration role is checking that late-stage loads and MMR reads are not corrupted by short jumps. Risk/study note: final `I2 = 2` shows the single `RAISE 6` path in this file still matters even though the dominant theme is load/MMR/jump interaction.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex3_raise_ls_mmrj_mvp.S`
Purpose: full EX3 combination test with interrupts, data loads, MMR reads, short jumps, reg moves, and grouped stack ops. Important symbols are `RAISE 2/5/6/7/8/9`, `loadsym p2, DATA`, `CSYNC`, and the `DATA` section contents; it integrates as a near-maximal late-pipeline stress case. Study note: compare against `c_seq_ex3_ls_mmrj_mvp.S` to isolate which final-state differences come only from handlers.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_wb_cs_lsmmrj_mvp.S`
Purpose: writeback-stage stress test that wraps the load/MMR/jump/move/pushpop pattern in frequent `CSYNC`. Important symbols are the repeated `CSYNC` barriers before loads and MMR reads, plus the same `DATA` source and `0xFFE02034` MMR address; it integrates as fence/writeback ordering coverage. Risk/study note: because the body is barrier-heavy, failures here often indicate ordering bugs rather than pure execution bugs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_wb_raisecs_lsmmrj_mvp.S`
Purpose: writeback-stage variant of the previous file with interrupts added, combining `RAISE`, `CSYNC`, loads, MMR, jumps, reg moves, and grouped push/pop. Important configuration is unchanged OS boot/vector setup plus the dense sequence of barriers and event injections; it integrates as one of the strongest end-to-end timing tests in this subset. Study note: the final `I0..I3` pattern is the quickest summary of which raised handlers executed on top of the already fenced WB-path traffic.
