## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_wb_rti_lsmmrj_mvp.S`
Purpose: operating-environment sequencer regression for RTI plus load/store, MMR access, short jumps, register moves, and `(R7:0)` push/pop multiple writeback ordering. Key symbols are the full EVT table setup in `BOOT`, the supervisor/user transition via `RETI`/`RTI`, `BEGIN`’s staged `RAISE` sequence, and handlers that mutate `I0`-`I3` while the mainline checks data/stack/MMR side effects with `CHECKREG`. Dependencies are the Blackfin test harness includes (`test.h`, `testutils.inc`, `std.inc`, `selfcheck.inc`, `gen_int.inc`, `symtable.inc`); integration-wise this is a broad simulator test for precise state restoration across asynchronous control transfers. Risks/study notes: it is tightly coupled to MMR addresses (`EVT*`, `EVT_OVERRIDE`), supervisor-mode stack handling, and contains dead-looking handler tails after `RTI` that appear intentional as “killed instruction” coverage.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_wb_rtn_lsmmrj_mvp.S`
This is the same overall sequencer/writeback stress pattern as the RTI variant, but it specifically exercises `RTN` behavior by routing `RAISE 2` through `NHANDLE` and returning with `RTN` instead of `RTI`. Important symbols/configuration are again the boot EVT initialization, `BEGIN`’s push/pop multiple sequences, the `DATA` table used for post-interrupt loads, and the final `I0`-`I3` checks proving handler side effects accumulated as expected. Integration role is as a near-A/B variant of the RTI test, isolating return-semantics differences; the main risk is that the visible code after `RTN` in `NHANDLE` is unreachable-by-design, so the file doubles as a pipeline-kill regression and is sensitive to simulator exactness.

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_wb_rtx_lsmmrj_mvp.S`
Purpose: sequencer/writeback stress for exception return via `RTX`, not just interrupt return, with deliberate illegal instruction words in handlers to force exception handling and RETX rewriting. The key symbol is `XHANDLE`, which reads `RETX`, increments multiple registers, advances the return PC by 4, and `RTX`s so the mainline observes modified values; `HWHANDLE`, `THANDLE`, `I7HANDLE`, `I8HANDLE`, and `I9HANDLE` inject `.dd 0xFFFFFFFF` to create the faulting path. Dependencies and harness are the same Blackfin operating-environment includes, but the integration role is narrower: this file validates that exception restart/skip behavior preserves intended writeback ordering around stack, jump, and MMR operations. Study note: the changed golden values versus the RTI/RTN variants are the real signal here, and the file is highly sensitive to exact fault-PC handling.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ujump.s`
This is a minimal unconditional short-jump control-flow test. The chain `LAB1 -> LAB5 -> LAB4 -> LAB3 -> LAB2 -> STOP -> END` proves the jumps land correctly, while the expected zero values in `R6`/`R7` show the instructions placed after `JUMP.S` in those spots must not commit. It depends only on `testutils.inc` and serves as a compact simulator regression for short-jump sequencing and killed fall-through instructions.

## `sources/binutils-gdb/sim/testsuite/bfin/cc-alu.S`
Purpose: verify `CC = A0 op A1` compare semantics and the exact `ASTAT` bit patterns they produce. The important machinery is the macro stack: `CHECK_ASTAT`, `_acc_test`, `acc_test`, and `acc_ex_test`, plus the expected flag bundles (`_EQ`, `_POS_GT`, `_POS_LT`, `_NEG_GT`, `_NEG_LT`) and boundary definitions `MAX_POS`/`MAX_NEG`. Integration-wise this is a dense arithmetic-flag regression for accumulator compares, relying on `test.h`/`testutils.inc`; the main risk is that it asserts exact ASTAT encodings, not just boolean outcomes, so even small simulator flag bugs fail it immediately.

## `sources/binutils-gdb/sim/testsuite/bfin/cc-astat-bits.s`
This file directly encodes the `CC <-> ASTAT bit` instruction family byte-by-byte, including reserved bits that the normal assembler syntax does not expose. `_do` recursively walks bit positions 31 down to 0, synthesizes before/after ASTAT values, emits the two-byte opcode, and checks the whole register image; bit 5 is skipped for the invalid `CC = CC` case. Its integration role is decoder and semantics coverage for obscure ASTAT-bit transfer operations, and the main risk is that it intentionally bypasses normal mnemonic-level safety.

## `sources/binutils-gdb/sim/testsuite/bfin/cc0.s`
Purpose: regression for overflow/flag behavior on `0x80000000 + 0x80000000`. It checks that `V` and `AC0` become visible through `CC`, that the resulting zero sets `AZ`, and then confirms the boolean materialization path by copying `CC` into `R0`. It is a very small but focused ASTAT/CC smoke test for arithmetic overflow.

## `sources/binutils-gdb/sim/testsuite/bfin/cc1.s`
This test covers `BITTST` feeding `CC` and conditional branches. It walks three bit probes on `R0`, using taken/not-taken `IF !CC JUMP` paths to confirm bit 2 and bit 12 are set while bit 1 is clear, and then validates the resulting arithmetic state with `DBGA`. Integration role: a compact branch-on-condition regression over bit-test-produced `CC`.

## `sources/binutils-gdb/sim/testsuite/bfin/cc5.S`
Purpose: validate accumulator add/transfer `R6 = ( A0 += A1 )`, including normal accumulation and positive/negative saturation cases. Key symbols are `data0` inputs, the explicit `ASTAT` resets, and the expected saturation flags `(_VS|_V|_V_COPY)` and `(_VS|_V|_V_COPY|_AC0|_AC0_COPY|_AN)`. It integrates as a focused accumulator datapath test; study note: one check in the negative-saturation block compares `R6` after loading `R7 = A0.x`, which is likely intentional legacy style or a typo-shaped fragility worth reading carefully.

## `sources/binutils-gdb/sim/testsuite/bfin/cec-exact-exception.S`
This is an exact-exception test in operating mode: a user-mode load from `0xffffffff` must abort immediately, leave source registers unchanged, and report `RETX` at the faulting instruction. `_evx` compares `RETX` to `_user_fail`, and also verifies `R0` and `P0` still match their pre-fault copies in `R1`/`P1`. Integration role: simulator CEC exactness for data faults, not just delivery of an exception.

## `sources/binutils-gdb/sim/testsuite/bfin/cec-ifetch.S`
Purpose: ensure `RETX` points to the excepting fetch/control-transfer instruction itself, not to its misaligned target. The user-side blocks `_i_rts`, `_i_jump`, `_i_jump_off`, and `_i_call` deliberately create bad return/jump/call targets, while `_evtx` checks `RETX == R6` and then rewrites `RETX = R5` to continue to the next case. This is a precise control-flow exception regression, especially relevant for indirect branches.

## `sources/binutils-gdb/sim/testsuite/bfin/cec-multi-pending.S`
This file exercises multiple latched/pending interrupts against masking and nesting rules. `set_evt`, `check_cec`, and `delay` build a stepwise scenario across IVG15, IVG12, IVG9, IVG6, and IVG5, checking exact `IPEND` and `ILAT` images after each mask/unmask transition. Integration-wise it is a strong CEC state-machine test; the main risk is timing sensitivity, since the `delay` loops assume the controller reacts before software reaches the explicit fail sites.

## `sources/binutils-gdb/sim/testsuite/bfin/cec-no-snen-reti.S`
Purpose: verify `RETI` LSB behavior when self-nesting (`SNEN`) is disabled. `_ivg11` confirms it is not re-entered despite a pending self-`RAISE`, that `RETI` bit 0 is clear on entry, and that repeated attempts to self-nest do not break masking; `_ivg13` then checks that even manually setting `RETI` bit 0 does not create self-nesting semantics on exit. It integrates as the “SNEN off” counterpart to the self-nesting RETI tests.

## `sources/binutils-gdb/sim/testsuite/bfin/cec-non-operating-env.s`
This is a robustness smoke test for the simulator in a non-operating environment. It executes privileged/CEC-related instructions (`csync`, `ssync`, `idle`, `raise`, `cli`, `sti`, `rti`, `rtx`, `rtn`, `usp`) and only cares that execution continues to `pass` instead of crashing or hanging. Integration role: defensive simulator behavior, not ISA-accurate OS semantics.

## `sources/binutils-gdb/sim/testsuite/bfin/cec-raise-reti.S`
Purpose: ensure `RETI` captures the correct return PC when an interrupt becomes active through different mechanisms. The staged EVT chain (`evt14 -> evt9 -> evt8 -> evt7 -> evt6`) raises interrupts via plain `RAISE`, after early nesting enable, under `cli/sti`, and with manual `IMASK` manipulation, checking each handler sees the saved PC in `RETI`. The file is very pipeline-sensitive; the self-loop in `evt7` is there specifically to avoid false advance past a fail label before the IVG fires.

## `sources/binutils-gdb/sim/testsuite/bfin/cec-snen-reti.S`
This is the `SNEN`-enabled counterpart to `cec-no-snen-reti.S`. `_ivg11` expects `RETI` bit 0 to be set only on self-nested entries, recursively self-raises a few times, and `_ivg13` later checks that a manually LSB-set `RETI` is respected so execution returns into the same handler level. Integration role: privilege/nesting correctness for the self-nesting path, with the counter `R7` acting as the observable nesting depth.

## `sources/binutils-gdb/sim/testsuite/bfin/cec-syscfg-ssstep.S`
Purpose: test hardware single-step exceptions. `SYSCFG = 1` enables stepping, user code sets bits 0..15 in `R7`, and `_evx` verifies the `SEQSTAT` exception reason is `0x10`, then rotates `R6` one bit at a time so `R6` must match `R7` on each exception before continuing with `RTX`. It integrates as a precise CEC/debug facility regression.

## `sources/binutils-gdb/sim/testsuite/bfin/cec-system-call.S`
This models a Linux-style system-call bounce between exception level 3 and IVG15. User code executes `EXCPT 0`; `_evx` confirms `RETX` points to `_next_user`, raises IVG15, and returns with `RTX`; `_evt15` then confirms `RETI` also points to `_next_user` before `RTI`ing back to user mode. Integration role: return-address correctness across stacked exception/interrupt transitions.

## `sources/binutils-gdb/sim/testsuite/bfin/cir.s`
This is a small circular-addressing edge test. It sets `B0 = 0`, `I0 = 0x1100`, `L0 = 0x10c0`, `M0 = 0`, then performs `I0 += M0` and expects `I0` normalized to `0x40`. The study value is the modulo-address normalization rule when the current index is already outside the circular window.

## `sources/binutils-gdb/sim/testsuite/bfin/cir1.s`
Purpose: broad DAG circular-buffer arithmetic coverage. The macro families `daginit`, `dagadd`, `dagsub`, and `dag` test many combinations of `I0/B0/L0/M0`, including zero length, zero base, positive base, large lengths, huge modifiers, and wraparound across signed-looking values. Integration role: this is one of the stronger pure-address-generator regression files, with hand-coded expected values acting as the oracle.

## `sources/binutils-gdb/sim/testsuite/bfin/cli-sti.s`
This operating-mode test checks interrupt masking semantics of `cli`/`sti`. First it proves that writing zero cannot mask levels `<= EVT4`, then it proves a broader mask (`0xff`) survives a `cli` round trip for higher levels. It integrates as a small CEC/MMR privilege smoke test.

## `sources/binutils-gdb/sim/testsuite/bfin/cmpacc.s`
This is an older/manual accumulator compare regression. It constructs `A0`/`A1` by writing `X` and `W` halves directly, performs `A0==A1`, `A0<A1`, and `A0<=A1`, and validates the resulting `ASTAT` images with `DBGA`. Integration role: flag semantics for accumulator compares without the macro abstraction used in `cc-alu.S`.

## `sources/binutils-gdb/sim/testsuite/bfin/cmpdreg.S`
Purpose: verify `cc = r1 == r0` on full data registers and the exact ASTAT bits it sets. It covers equality for `0x80000000`, equality for `0x7fffffff`, and inequality between signed extremes, expecting `_AC0|_AC0_COPY|_CC|_AZ` for equal cases and `_UNSET` for the mismatch. This is a narrow data-register compare/flag regression.

## `sources/binutils-gdb/sim/testsuite/bfin/compare.s`
This is the minimal compare-and-branch smoke test: `R0 == R1` sets `CC`, and two `IF !CC JUMP` instructions, one with `(bp)`, must both fall through to `pass`. Its purpose is basic compare correctness plus predicted-branch syntax coverage.

## `sources/binutils-gdb/sim/testsuite/bfin/conv_enc_gen.s`
Purpose: demonstrate and validate a generic rate-1/2 convolutional encoder using `BXORSHIFT`/`BXOR` as parity reducers. Key symbols are the nested `l$0`/`m$0`/`i$1` loops, the polynomial masks in `R2.H = 0xa01d` and `R3.H = 0x12f4`, and the encoder state held in `A0`. Integration role: realistic DSP/control-flow code that stresses bit-reduction instructions, rotate-through-`CC`, and loop setup; study note: the long comments are more architectural than the actual four-output test.

## `sources/binutils-gdb/sim/testsuite/bfin/cycles.s`
This file tests the `CYCLES`/`CYCLES2` special registers. It verifies `CYCLES` starts “small” after reset, `CYCLES2` initially preserves the explicitly written value, and that writing `CYCLES2` later does not take effect until `CYCLES` is read and reloads the shadow. Integration-wise it is simulator-specific special-register behavior coverage.

## `sources/binutils-gdb/sim/testsuite/bfin/d0.s`
Purpose: small circular/DAG arithmetic checks with `I1`/`I2`, base/length/modifier, and add/subtract updates. The expected values `0x000c`, `0x00f2`, and `0x1000` show wrap and no-wrap cases. It integrates as a compact address-generator smoke test.

## `sources/binutils-gdb/sim/testsuite/bfin/d1.s`
This is another one-case DAG normalization test. With `I0 = 0x1100`, `L0 = 0x10c0`, `M0 = 0`, and `B0 = 0`, `I0 += M0` must normalize to `0x40`. It overlaps conceptually with `cir.s` and helps catch regressions in modulo address canonicalization.

## `sources/binutils-gdb/sim/testsuite/bfin/d2.s`
Purpose: combine circular addressing with `BREV` updates. The loop repeatedly executes `I0 += M0 (BREV)`, uses the result as an index into `vals`, and expects the byte table to return the decrementing loop count, proving bit-reversed stepping order. Integration role: simulator coverage for `BREV` DAG arithmetic and byte loads.

## `sources/binutils-gdb/sim/testsuite/bfin/dbg_brprd_ntkn_src_kill.S`
This is a debug/trace-buffer test for branches that are predicted but not taken and then killed at different pipeline stages. `IGV15_ISR` enables `TBUFCTL`, sets `CC = R7 == R6` false, then emits `EXCPT n` followed by 0..7 `NOP`s and `IF !CC JUMP 4 (BP)` so the branch source should be tracked even though it is squashed. Integration role: trace buffer correctness under speculative control flow; risks are high because the file assumes exact pipeline-stage labeling and uses a custom exception handler to drain `TBUF`.

## `sources/binutils-gdb/sim/testsuite/bfin/dbg_brtkn_nprd_src_kill.S`
This is the complementary trace-buffer test for branches that are taken but not predicted. The structure mirrors the previous file, but the branch is `IF CC JUMP 4` without the `(BP)` prediction hint, so the simulator must record source PCs for late-killed taken branches. It shares the same heavy dependence on operating mode, exact exception cause decoding, and `TBUF` readout behavior.

## `sources/binutils-gdb/sim/testsuite/bfin/dbg_jmp_src_kill.S`
Purpose: ensure unconditional `JUMP` source instructions are still tracked in the trace buffer when they are killed at various pipeline stages by an exception. `IGV15_ISR` again emits `EXCPT` plus staged `NOP`s, but uses `JUMP 4` rather than conditional branches. Integration role: the jump-specific member of the trace-source-kill family; like the others, it is very layout- and pipeline-sensitive.

## `sources/binutils-gdb/sim/testsuite/bfin/dbg_tr_basic.S`
This is a basic supervisor-mode trace-buffer power/enable test. The file pads `.text` with `.space` so exact PC values line up, toggles `TBUFCTL` through off/on combinations, executes short jumps with intentionally killed instructions, then reads exact `TBUFSTAT`/`TBUF` entries to confirm only the powered+enabled interval produced trace data. Study note: the fixed golden PCs (`0x2d2`, `0x2c0`) mean source layout is part of the test contract.

## `sources/binutils-gdb/sim/testsuite/bfin/dbg_tr_simplejp.S`
Purpose: verify that ordinary short jumps are recorded correctly in the trace buffer. After enabling `TBUFCTL`, the test executes a three-jump chain and then reads back exact source/target PC pairs in reverse order from `TBUF`, checking counts in `TBUFSTAT` along the way. Integration role: simpler trace correctness than the kill tests, but still tightly coupled to instruction addresses and the `.space 0x5e` padding.

## `sources/binutils-gdb/sim/testsuite/bfin/dbg_tr_tbuf0.S`
This file tests trace-buffer behavior with `TBUFCTL = 0x0b`, enabling power, trace, and a nonzero `CMPLP` mode. The control-flow sequence uses both `JUMP.S` and `JUMP (PC+P1)` to ensure dead code at `LABEL1`/`LABEL4` never executes, then checks four exact trace entries. Risks/study notes: it depends on exact PC layout and contains “manual translation” warnings around two `LD32` comments, so it is especially brittle.

## `sources/binutils-gdb/sim/testsuite/bfin/dbg_tr_umode.S`
Purpose: trace-buffer validation in user mode rather than supervisor mode. Supervisor code powers/enables tracing, drops to `STARTUSER`, user code performs jumps, and `EXCPT 0..3` trigger `XHANDLE`, which snapshots `TBUFSTAT` and several `TBUF` entries into `R2`/`R1`/`R0`/`R3`/`R4`/`R5`/`R6`/`R7`; the mainline then compares those snapshots with exact constants. Integration role: end-to-end trace visibility across privilege levels and exceptions.

## `sources/binutils-gdb/sim/testsuite/bfin/disalnexcpt_implicit.S`
This is a broad regression for instructions that implicitly carry disaligned-load semantics when issued in parallel with memory reads. After making `I0`..`I3` point at the same stack word with alignments 0,1,2,3, the macros exercise `BYTEPACK`, `BYTEUNPACK`, `SAA`, `BYTEOP1P`, `BYTEOP2P`, `BYTEOP3P`, `BYTEOP16P`, and `BYTEOP16M` paired with `[I#]` load forms, always expecting to read `0x12345678`. Integration role: parallel-issue memory semantics and implicit alignment handling, with a very wide instruction surface.

## `sources/binutils-gdb/sim/testsuite/bfin/div0.s`
Purpose: simple signed divide smoke tests using `DIVS` followed by 16 `DIVQ` iterations. It covers 70/5, 3272/55, and 32767/55 and checks the low-half quotient results 14, 59, and 595. Integration-wise it validates the standard division loop pattern.

## `sources/binutils-gdb/sim/testsuite/bfin/divq.s`
This is the exhaustive division regression in the subset. The `divide` macro left-shifts the dividend, runs `DIVS` plus 15 `DIVQ`s, sign-extends `R0.L`, and compares against the assembler’s compile-time `(\num / \den)` result across a very large matrix of numerator/divisor pairs. Integration role: high-volume arithmetic correctness testing for divide, with the main study note that the oracle is generated by the assembler itself.

## `sources/binutils-gdb/sim/testsuite/bfin/dotproduct.s`
Purpose: compute a 128-sample dot product from two 1.15 input buffers using separate accumulators for low and high halves. The core loop loads `R0`/`R1`, accumulates `A1 += R0.H * R1.H` and `A0 += R0.L * R1.L`, then folds the totals with `R0 = ( A0 += A1 )` and compares against `0x00545600`. It integrates as a straightforward DSP MAC example and correctness test.

## `sources/binutils-gdb/sim/testsuite/bfin/dotproduct2.s`
This is the pipelined/lsetup version of the same vector dot product. It hoists the first loads before `loop1`, then uses a parallel MAC/load form inside the hardware loop and finishes with one final MAC after the loop before checking the split result words. Study value: this is a good example of Blackfin loop pipelining idioms compared to the scalar `dotproduct.s` version.

## `sources/binutils-gdb/sim/testsuite/bfin/double_prec_mult.s`
Purpose: implement an integer 32x32 multiply and return the upper 32 bits of the 64-bit product using partial 16x16 multiplies. The important sequence is `A1 = R0.H * R1.L`, `A0 = R0.L * R1.L (FU)`, a few aligned adds/shifts, then `A0 += R0.H * R1.H (IS)` with `R7 = A0.w` stored to `output`. Integration role: algorithmic DSP regression for multiply, carries, and shifts; only the first four outputs are checked even though ten inputs are processed.

## `sources/binutils-gdb/sim/testsuite/bfin/dsp_a4.s`
This file covers 32-bit add/subtract with and without saturation. It explicitly validates result words and `AZ`/`AN`/`V`/`VS`/`AC0` behavior for positive overflow, negative overflow, zero result, and saturating add/sub cases. Integration role: core ALU flag semantics.

## `sources/binutils-gdb/sim/testsuite/bfin/dsp_a7.s`
Purpose: test packed halfword mixed add/sub forms like `R0 +|- R1`, `R0 -|+ R1`, and `R0 -|- R1`, especially under saturation. The cases target negative and positive saturation boundaries and verify not only packed results but also the exact condition-code view of `ASTAT`. It integrates as SIMD-style ALU coverage.

## `sources/binutils-gdb/sim/testsuite/bfin/dsp_a8.s`
This is the dual-result packed add/sub regression where two operations issue together, e.g. `R6 = R0 + R1, R7 = R0 - R1`. It tests non-saturating overflow and saturating positive behavior, checking both destination ordering and the shared flag result. Integration role: combined-lane execution semantics rather than single-result arithmetic.

## `sources/binutils-gdb/sim/testsuite/bfin/dsp_d0.s`
Purpose: verify basic 32-bit loads through index registers with post-increment and modifier increments. It first walks `vec` with `[I0++]`, then reloads from the start and uses `[I3 ++ M1]` to show custom stepping through the same data. This is a very small DAG/data-load regression.

## `sources/binutils-gdb/sim/testsuite/bfin/dsp_d1.s`
This file tests circular-buffer pointer progression over a small `.space` buffer with multiple modifiers and access widths. The expected pointer offsets after `[I0 ++ M1]`, `[I0 ++]`, `[I0 --]`, and `W [I0 ++]` prove wrap-around and address advancement semantics for both word and long accesses. It integrates as a more procedural companion to the macro-heavy `cir1.s`.

## `sources/binutils-gdb/sim/testsuite/bfin/dsp_neg.S`
Purpose: regression for negate instructions `-dreg (ns)` and `-dreg (s)`, including multi-issue with a memory load. The first case uses `r2 = -r1 (ns) || r3=[i0++]` and checks both the numeric result and `_AN`; the second negates `0x80000000` with saturation and expects `0x7fffffff` plus overflow bits. Integration role: negate datapath plus issue-slot interaction.

## `sources/binutils-gdb/sim/testsuite/bfin/dsp_s1.s`
This is a `BITMUX(...)(ASR)` test over two source registers and accumulator `A0`. It loads known patterns from `data0`, runs two scenarios, and checks the shifted registers plus the inserted/sign-propagated bits now visible in `A0.w` and `A0.x`. Integration role: special shift/bit-manipulation semantics with accumulator destinations.

## `sources/binutils-gdb/sim/testsuite/bfin/e0.s`
Purpose: prove a software exception raised from user mode reaches EVT3 and preserves the exception number in `SEQSTAT`. It manually programs `EVT3`, drops to user mode, executes `EXCPT 10`, and the handler masks the low 6 bits of `SEQSTAT`, checks for `0x0a`, then returns with `RTX`. It is guarded with `.ifndef BFIN_HOST`, so it is simulator-specific rather than host-generic.

## `sources/binutils-gdb/sim/testsuite/bfin/edn_snafu.s`
This looks like a regression for byte scanning under `LSETUP` with an unusual negative loop count setup (`p1 = -1`). The code writes two nonzero words and one zero word to `foo`, then scans bytes until the zero byte is found and verifies the pointer ends 10 bytes from the start. Study note: the loop structure is odd enough that the real target is probably a previous simulator bug around loop termination or byte loads.

## `sources/binutils-gdb/sim/testsuite/bfin/eu_dsp32mac_s.s`
Purpose: check scaled MAC behavior and rounding forms. The first block verifies `R2.H = ( A1 = R1.L * R0.L ), A0 += ... (S2RND)` produces the expected rounded high-half, while the second uses extreme halfwords and `ISS2`/`M` forms to confirm the rounded/saturated low result and that flags are cleared/updated appropriately. Integration role: DSP32 MAC scaling semantics.

## `sources/binutils-gdb/sim/testsuite/bfin/events.s`
This is a simulator event-processing stress test. It simply executes enough instructions in a counting loop that the simulator’s internal event machinery should stop/restart the CPU multiple times, then confirms the final count hit 100000 exactly. Integration role: runtime scheduler robustness, not a specific Blackfin opcode corner case.

## `sources/binutils-gdb/sim/testsuite/bfin/f221.s`
Purpose: user-mode exception handling for an intentionally bad encoded instruction stream. `UserCode` seeds a number of registers, enters a raw 8-byte `0xff` block between `.Lskip_start` and `.Lskip_end`, and the handler advances `RETX` by the exact block length so execution resumes after it. This integrates as a precise exception-skip regression and is also host-guarded.

## `sources/binutils-gdb/sim/testsuite/bfin/fact.s`
This file implements recursive factorial in assembly and validates results from 1! through 13!. `_fact` uses `LINK 0`, saves `R7`, performs the recursive call for `n >= 2`, multiplies on unwind, and restores state with `UNLINK`/`RTS`. Integration role: stack frame, call/return, recursion, and arithmetic truncation coverage in one compact example.

## `sources/binutils-gdb/sim/testsuite/bfin/fir.s`
Purpose: compute a direct FIR filter two outputs at a time using dual MACs and staggered data/coefficient loads. The key structure is the nested `LSETUP` loops over input and coefficient buffers, with `P0` advancing by two samples per outer iteration and `A1`/`A0` accumulating adjacent outputs in parallel. Integration role: realistic DSP kernel coverage; study note: the comments are important because the load/accumulate scheduling is intentionally nontrivial.

## `sources/binutils-gdb/sim/testsuite/bfin/fsm.s`
This is a small finite-state-machine control-flow test. `R0` acts as the current state, `R1` accumulates side effects, and the code uses ordered comparisons, predicted back-branches, and `BITSET` to walk to the final state `20` with `R1 == 140`. Integration role: branch/control-flow correctness over a more complex graph than the tiny jump smoke tests.

## `sources/binutils-gdb/sim/testsuite/bfin/getpid.c`
Purpose: basic libc/syscall smoke test for `getpid()` under the simulator toolchain (`# cc: -msim`). The program only checks `pid >= 0`, prints an error via `perror` on failure, and emits `pass` otherwise. Integration role: C runtime/syscall plumbing rather than ISA-level execution.

## `sources/binutils-gdb/sim/testsuite/bfin/greg2.s`
This is a small general-register/pointer-register transfer test. It loads `R3`, copies it into `P5`, overwrites only `P5.L`, then copies back to `R5` and checks that the high half remained `0x1234`. It covers cross-register-class move semantics and halfword writes.

## `sources/binutils-gdb/sim/testsuite/bfin/hwloop-bits.S`
Purpose: verify how hardware loop registers’ low bits behave across privilege transitions. The macro `check_hwloop_regs` checks both loop banks, and the test proves `LT` clears LSB on load, `LB` retains LSB until lowering to user mode, user mode sees cleared `LB` LSBs, and a later exception re-establishes supervisor-visible bits as specified. Integration role: privilege-sensitive hardware loop metadata handling.

## `sources/binutils-gdb/sim/testsuite/bfin/hwloop-branch-in.s`
This file tests entering a hardware loop at different points via `RTS` and `JUMP (P1)`. The labels `hws`, `hwm`, `hwe`, and `hwp` represent start/middle/end/post regions; the macro families prepare `LT0`/`LB0`, seed `LC0`, and then check `R5`/`R6`/`R7` increments and the resulting `LC0`. Integration role: corner-case semantics when control flow jumps into an already-declared loop body.

## `sources/binutils-gdb/sim/testsuite/bfin/hwloop-branch-out.s`
Purpose: validate leaving a hardware loop early via `JUMP` or `CALL` from the start, middle, or end of the loop body. The test macros encode expected counts for `R5`/`R6`/`R7` and the final `LC0`, distinguishing plain exits from call-outs that return later through `__ret`. It integrates as complementary coverage to `hwloop-branch-in.s`.

## `sources/binutils-gdb/sim/testsuite/bfin/hwloop-lt-bits.s`
This is the smallest hardware-loop bit test: writing `LT0` or `LT1` must clear bit 0. It loads `0xaaaa5555`, clears a copy locally, writes the raw value into both LT registers, and verifies both read back with LSB cleared. Integration role: one-rule regression for LT write semantics.

## `sources/binutils-gdb/sim/testsuite/bfin/hwloop-nested.s`
Purpose: regression for overlapping nested hardware loops that share an end label. The outer loop runs over labels `1f..3f`, the inner loop over `2f..3f`, and the test checks mid-execution that `R0`, `R1`, `LC0`, and `LC1` match the expected nesting state when `R1 == 2`. It covers a subtle loop-control bookkeeping case.

## `sources/binutils-gdb/sim/testsuite/bfin/i0.s`
This is a mixed register/immediate/basic arithmetic smoke test. It checks low/high half writes on `R0`, transfer through `I0`, sign extension of several immediates, preservation of untouched halves, and one add that carries into the high half. Integration role: broad foundational behavior for integer register operations.

## `sources/binutils-gdb/sim/testsuite/bfin/iir.s`
Purpose: implement a two-stage cascaded biquad IIR in 1.15 fixed point. The important symbols are `state`, `Coeff`, `input`, and the staged use of `I0` for state load and `I2` for state store so the next iteration’s load can be hoisted without clobbering the old state. Integration role: substantial DSP algorithm coverage over MACs, packing, loop setup, and accumulator reuse; the comments explain the scaling assumptions and are part of the study value.

## `sources/binutils-gdb/sim/testsuite/bfin/issue103.s`
This is a targeted regression for a parallel issue form that reads `A1` while writing `A0`: `R5 = A1 , A0 = R1.L * R0.L (FU)`. The expected `R5 == 0xffffffff` proves the old `A1` value is transferred correctly and not corrupted by the concurrent multiply. Integration role: hazard/order correctness.

## `sources/binutils-gdb/sim/testsuite/bfin/issue109.s`
Purpose: regression for 16-bit arithmetic shift with the boundary magnitude `-32`. `R1.L = 0x8000`, `R0.L = -32`, and `ASHIFT R1.L BY R0.L` must sign-fill to `0xffff`. This is a very narrow shift-decoder edge-case test.

## `sources/binutils-gdb/sim/testsuite/bfin/issue112.s`
This file targets a parallel multiply/accumulator writeback corner case. It seeds `A0` and `A1`, then executes `A1 += R0.L * R1.L (M), R0.L = ( A0 = R0.H * R1.H ) (IH)` and checks the visible `A1.w`/`A1.x` pieces afterward. Integration role: issue-slot ordering and accumulator result formatting.

## `sources/binutils-gdb/sim/testsuite/bfin/issue113.s`
Purpose: verify `SIGNBITS A0` writes only `R0.L` and preserves `R0.H`. After setting `A0.x = 0x10` and seeding `R0` with `0x0006:0x0038`, the instruction should leave `R0.H = 0x0006` and set `R0.L = 0xfffa`. It is a small special-op regression.

## `sources/binutils-gdb/sim/testsuite/bfin/issue117.s`
This regression checks `( A0 = R0.L * R1.L ) (S2RND)` rounding on a simple product. With `0x0400 * 0x0010`, the rounded result stored in `R2.L` must be `1`. Integration role: fixed-point rounding correctness for scaled multiply.

## `sources/binutils-gdb/sim/testsuite/bfin/issue118.s`
Purpose: validate accumulator negate flags. `A0` is initialized to `1`, negated, and then the code reads condition bits individually, expecting only `AN` to be true and all overflow/zero indicators false. It is a focused ASTAT regression around accumulator negation.

## `sources/binutils-gdb/sim/testsuite/bfin/issue119.s`
This file targets destination ordering for mixed multiply forms. One line writes `R2.H = ... (M), R2.L = ... (TFU)`, another writes full-register destinations `R3 = ... (M), R2 = ... (FU)`, and the checks verify both halves/results land correctly. Integration role: multi-result multiply encoding semantics.

## `sources/binutils-gdb/sim/testsuite/bfin/issue121.s`
Purpose: prove `RND12` can produce zero without setting overflow bits. The operands `32767` and `-32768` are combined with `R0.L = R0 + R1 (RND12)`, and the file checks `AZ == 1` with all `AV*` bits clear. It is a pure flag regression.

## `sources/binutils-gdb/sim/testsuite/bfin/issue123.s`
This is a small parallel-halfword multiply regression. `R6.H = R4.H * R0.L (M), R6.L = R4.L * R0.H (ISS2)` must produce `0x8000` in both halves. Integration role: result-lane placement and rounding/mode interaction.

## `sources/binutils-gdb/sim/testsuite/bfin/issue124.s`
Purpose: accumulator addition with only the `X` halves populated. `A0` and `A1` are both set to `x = 0x80`, `w = -1`, then `R5 = ( A0 += A1 )` is executed and the test checks `A0.w == 0` and `A0.x == 0xff80`. This targets accumulator carry/extension behavior rather than general arithmetic.

## `sources/binutils-gdb/sim/testsuite/bfin/issue125.s`
This is a sticky-flag regression for accumulator overflow. The first `A0 += A1` should set `AV0` and `AV0S`; the second `A0 += A1` where `A1 = 0` should clear the live overflow bit while leaving the sticky bit set. Integration role: correctness of transient vs sticky accumulator overflow flags.

## `sources/binutils-gdb/sim/testsuite/bfin/issue126.s`
Purpose: ensure pointer-register arithmetic with shifts does not accidentally modify `ASTAT`. After initializing registers to zero, it computes `P1 = ( P1 + P0 ) << 2` and `P2 = ( P2 + P0 ) << 1`, then checks `ASTAT` stayed zero. This is a narrow side-effect regression.

## `sources/binutils-gdb/sim/testsuite/bfin/issue127.s`
This file targets `SAA ( R1:0 , R3:2 ) (R)` behavior. After seeding both accumulators and general registers, it executes `SAA` and verifies that `A0.x` and `A1.x` are both zero. Integration role: special-accumulator op semantics and accumulator high-part cleanup.

## `sources/binutils-gdb/sim/testsuite/bfin/issue129.s`
Purpose: regression for `BREV` arithmetic on pointer registers. Two cases add a bit-reversed `P0` into `P4` and then compare the resulting high/low halves after copying `P4` back to `R0`. It covers a relatively obscure address-generation mode.

## `sources/binutils-gdb/sim/testsuite/bfin/issue139.S`
This is a multi-case regression for packed add/sub forms with `ASR`/`ASL`, optional saturation, and carry/overflow mode flags. Most cases check that `ASTAT` remains zero, while the final saturation case (`R1.L = 0x7fff`) expects `(_VS|_V|_V_COPY)` and specific packed results. Integration role: decode/flag correctness for several combined modifiers on one opcode family.

## `sources/binutils-gdb/sim/testsuite/bfin/issue140.S`
Purpose: verify that multiplying `-32768 * -32768` sets the expected overflow/saturation flags. The file only checks `ASTAT == (_VS|_V|_V_COPY)` after `R4 = R6.L * R1.H`, so its focus is flags, not the numeric result. It is a compact overflow regression.

## `sources/binutils-gdb/sim/testsuite/bfin/issue142.s`
This file is another `SAA` regression with full-width accumulator inputs and `I0`/`I1` seeded to small values. After `SAA ( R3:2 , R3:2 ) (R)`, it checks precise `A0.w` and `A1.w` results while requiring both `A0.x` and `A1.x` to remain zero. Integration role: exact arithmetic behavior for this special accumulator instruction.

## `sources/binutils-gdb/sim/testsuite/bfin/issue144.s`
Purpose: verify that plain `R0 *= R0` does not leave garbage in accumulator `A0`. It tests `1 * 1` and then a mixed `0x7fffffff`/`-1`-style value, reading back `A0.w` and `A0.x` afterward and expecting zeros. Integration role: side-effect discipline between register multiply and accumulator state.

## `sources/binutils-gdb/sim/testsuite/bfin/issue146.S`
This is an accumulator add/sub saturation/flag regression. With seeded `A0`/`A1`, the parallel `R3 = A1 + A0, R7 = A1 - A0 (S)` must produce an `ASTAT` image of `(_VS|_V|_V_COPY|_AN)`. Integration role: combined accumulator arithmetic and flag update correctness.

## `sources/binutils-gdb/sim/testsuite/bfin/issue175.s`
Purpose: verify packed saturating add/sub with `ASL` on extreme halfword values and then on zeros. The first block checks both results saturate to `0x80007fff` and that `ASTAT` contains the expected low/high parts; the second block proves the zero case yields only the zero flag. Integration role: packed-lane saturation plus flag aggregation.

## `sources/binutils-gdb/sim/testsuite/bfin/issue205.s`
This file targets `EXPADJ` in parallel with a memory store. `R0.L = EXPADJ( R2 , R1.L ) || [ P2 ] = R0` must both compute the adjusted exponent in `R0` and store the precomputed word intact so a reload into `R6` sees `0xffff0017`. Integration role: data hazard/order correctness between ALU result generation and memory side effects.

## `sources/binutils-gdb/sim/testsuite/bfin/issue257.s`
Purpose: regression for `RND20` subtraction into a register half. `R2.H = R0 - R1 (RND20)` is expected to produce zero, and the file then checks `AZ == 1` and `AN == 0`. It is a small arithmetic-rounding flag test.

## `sources/binutils-gdb/sim/testsuite/bfin/issue272.S`
This regression ensures `RND12` large negative results do not spuriously set `AV0`. The subtraction into `R2.H` must yield `0x80000000`, and `ASTAT` must show `(_VS|_V|_V_COPY|_AN)` only. Integration role: bug-fix coverage for overflow-vs-negative flag interaction.

## `sources/binutils-gdb/sim/testsuite/bfin/issue83.s`
Purpose: shift edge-case regression for several boundary counts. It covers arithmetic right shift of `0x80000000`, left shift of `1` by 31, and variable right shift of `0x7fffffff`-like input by 31, checking condition bits individually each time. Integration role: ensure no bogus `AV*` flag setting at shift boundaries.

## `sources/binutils-gdb/sim/testsuite/bfin/issue89.s`
This file tests accumulator rotate by a variable count. `A0` is built from `R7`, rotated by `R2.L`, and the expected `A0.w`/`A0.x` pieces are checked through `R4`/`R5`. Integration role: special accumulator rotate semantics.

## `sources/binutils-gdb/sim/testsuite/bfin/l0.s`
Purpose: basic memory load regression across 32-bit, 16-bit, and 8-bit reads with signed and zero extension. The three tables are arranged to check endianness, extension behavior, and that loading into `P1` from memory preserves the expected full 32-bit address-like value when copied back to `R0`. Integration role: foundational load semantics for the simulator.

## `sources/binutils-gdb/sim/testsuite/bfin/l0shift.s`
This is a trivial regression: shifting a register right by zero must leave it unchanged. `r5 = r2 >> 0` should preserve both halves of `r2`. It likely exists because a previous optimizer/decoder path mishandled zero counts.

## `sources/binutils-gdb/sim/testsuite/bfin/l2_loop.s`
Purpose: validate `LSETUP` loop boundary behavior when both loop-start and loop-end instructions write memory with post-increment. The loop stores `r0` to `[i0++]` twice per trip for 10 iterations, and the final pointer delta of `0x50` proves both writes executed the expected number of times. Integration role: hardware loop accounting.

## `sources/binutils-gdb/sim/testsuite/bfin/link-2.s`
This is a concise `LINK`/`UNLINK` frame-size test. It verifies `LINK 0x20` moves `SP` by `8 + 0x20`, then `UNLINK` restores the original `SP`. Integration role: stack-frame immediate-size semantics.

## `sources/binutils-gdb/sim/testsuite/bfin/link.s`
Purpose: fuller `LINK`/`UNLINK` validation with known `FP` and `RETS` values. It checks that `LINK 0` pushes both values, makes `FP == SP`, and that `UNLINK` restores `SP`, `RETS`, and `FP` exactly from the stack. Integration role: core subroutine frame semantics, not just stack delta arithmetic.
