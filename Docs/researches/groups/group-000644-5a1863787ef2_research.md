## `sources/binutils-gdb/sim/testsuite/bfin/c_cc_regmvlogi_mvbrsft_s1.s`
Purpose: exercises a long dependency chain where `CC` is seeded through `ASTAT = Rn`, then consumed by `IF CC` moves, `BITTST`, branches, shifts, MACs, and rotate/accumulator reads. Symbols/config: `# mach: bfin`, `start`, two independent test blocks, `CHECKREG`, and dense use of Blackfin DSP ops like `ROT`, `S2RND`, `A0.w`. Dependencies/integration: relies on `testutils.inc` macros and serves as a sequence-level simulator regression rather than an isolated opcode test. Risks/study notes: very stateful; bugs can hide in flag lifetime, branch-path selection, or interactions between logical flag setters and later DSP/shift instructions.

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc_regmvlogi_mvbrsft_sn.S`
Purpose: extends the previous `CC`-propagation scenario with pointer/index/modifier registers and accumulator side effects, mixing `ccmov`, branches, DAG updates, MACs, rotates, and `ASTAT`-based `CC` setup. Symbols/config: includes `test.h` for `_CC`, uses `INIT_*_REGS`, and verifies both general and pointer registers (`P1`, `P2`, `P4`). Dependencies/integration: depends on `test.h` plus `testutils.inc`; this is a broader architectural regression for control-flag use across register classes. Risks/study notes: good file for studying how `CC` interacts with non-DREG moves and DAG state; failures may reflect ordering hazards, not just compare logic.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_a0a1.S`
Purpose: validates `CC` flag generation for accumulator-to-accumulator compares `A0 == A1`, `<`, and `<=` across positive, negative, and equal cases. Symbols/config: uses `test.h` masks such as `_AC0`, `_AC0_COPY`, `_AZ`, `_AN`, `_CC`, `_UNSET`, and snapshots `ASTAT` after each compare. Dependencies/integration: ties simulator compare semantics to exact `ASTAT` bit patterns, not just branch behavior. Risks/study notes: exact flag encodings matter here; study as an oracle for accumulator compare side effects rather than arithmetic results.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_dr_dr.s`
Purpose: tests signed `CC` comparisons between data registers for equality, less-than, and less-or-equal, including positive/negative combinations and some `(IU)` checks. Symbols/config: repeated `CC = Rx op Ry`, `Rk = ASTAT`, and `CHECKREG` against raw flag words like `0x00001025`. Dependencies/integration: depends only on `testutils.inc`; it is a low-level regression for ASTAT encodings from DREG compares. Risks/study notes: mixes signed and unsigned forms in one file, so failures can indicate wrong compare mode selection or stale flag propagation.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_dr_dr_uu.s`
Purpose: unsigned companion to the DREG-vs-DREG compare test, focusing on `(IU)` behavior for `<` and `<=` over the same value patterns. Symbols/config: important distinction is explicit `(IU)` on non-equality compares while still sampling raw `ASTAT`. Dependencies/integration: complements the signed test by locking down unsigned ordering semantics in the simulator. Risks/study notes: useful for spotting sign-extension mistakes or incorrect reuse of signed compare microcode.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_dr_imm3.s`
Purpose: verifies signed compares between DREGs and 3-bit immediates, including positive and negative immediates and boundary-style small values. Symbols/config: uses direct forms like `CC = Rn == 1`, `CC = Rn < -4`, then captures `ASTAT`. Dependencies/integration: regression for immediate-compare decode plus flag-setting behavior. Risks/study notes: good encoding study case because it covers immediate sign interpretation and exact flag words together.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_dr_imm3_uu.s`
Purpose: unsigned variant of DREG-to-imm3 compare coverage, checking how `(IU)` alters `<` and `<=` outcomes while equality remains plain. Symbols/config: notable cases use positive literals in unsigned mode even when comments discuss negative immediates, showing the intended bit-pattern interpretation. Dependencies/integration: pairs with the signed imm3 test to separate compare semantics from decode issues. Risks/study notes: watch for confusing comments versus actual source operands; the executable truth here is the literal operand plus `(IU)` modifier.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_pr_imm3.s`
Purpose: validates predicate/pointer register compares against small immediates for `P1`-`P5`, `SP`, and `FP`. Symbols/config: `INIT_R_REGS 0`, many `imm32` loads into pointer registers, and `ASTAT` snapshots that expect `0x20`-style pointer compare flag patterns rather than DREG-style ones. Dependencies/integration: covers another operand class in the compare/flag subsystem. Risks/study notes: pointer-register compare flags differ visibly from DREG tests, so this file is useful when debugging register-class-specific ASTAT behavior.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_pr_imm3_uu.s`
Purpose: unsigned pointer-register vs imm3 compare coverage, emphasizing `(IU)` behavior for `P*`, `SP`, and `FP`. Symbols/config: same structure as the signed pointer test but with unsigned modifiers on `<` and `<=`. Dependencies/integration: provides the unsigned half of pointer compare regression coverage. Risks/study notes: because pointer registers are often treated as addresses, this file is a practical oracle for unsigned ordering semantics in the simulator.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_pr_pr.s`
Purpose: tests signed predicate/pointer-register compares against other pointer registers over positive and negative values. Symbols/config: uses `INIT_P_REGS`, `INIT_R_REGS`, pointer loads via `imm32`, and raw `ASTAT` checks that mostly expect either `0x00000000` or `0x00000020`. Dependencies/integration: ensures pointer-register compare instructions map to the correct flag model. Risks/study notes: the last block switches to `R6/R7` compares despite pointer setup, so reading carefully matters when tracing intended coverage.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_pr_pr_uu.s`
Purpose: unsigned variant of pointer-register vs pointer-register compares, focusing on `<` and `<= (IU)` semantics. Symbols/config: equality is mostly omitted; the file is centered on unsigned ordering results and compact expected `ASTAT` values. Dependencies/integration: complements the signed PR/PR test and helps isolate compare-mode bugs. Risks/study notes: some checks reference registers not freshly written in the immediate preceding lines, so state carryover is part of the test contract.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_cc_dr_dr.s`
Purpose: verifies `IF CC` conditional moves between data registers under alternating `CC` states. Symbols/config: repeatedly flips `CC` with `CC = ! CC` and checks final register routing after cascaded moves. Dependencies/integration: pure control-dataflow regression for conditional move execution. Risks/study notes: because sources are reused after earlier moves, this tests read-after-write ordering as much as the move predicate itself.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_cc_dr_pr.s`
Purpose: tests `IF CC` conditional moves across DREG and PREG classes in both directions. Symbols/config: initializes `R*`, `P*`, `SP`, `FP`, then alternates `CC` to route values among register classes. Dependencies/integration: important integration test for cross-file register-transfer semantics under conditional execution. Risks/study notes: useful when debugging class-conversion or aliasing bugs; final state depends on multiple earlier successful moves.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_cc_pr_pr.s`
Purpose: covers `IF CC` conditional moves among pointer registers only. Symbols/config: four blocks load distinct PREG patterns, toggle `CC`, and verify copy propagation through `P1`-`P5`, `SP`, `FP`. Dependencies/integration: isolates pointer-register conditional move behavior from DREG interactions. Risks/study notes: later moves often consume values already conditionally overwritten, so failures can cascade and obscure the first bad transfer.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_ncc_dr_dr.s`
Purpose: `IF !CC` counterpart to the DREG conditional-move test. Symbols/config: same move patterns as the `CC` file but with negated predicates and explicit `CC` toggles. Dependencies/integration: confirms that predicate inversion is implemented correctly rather than merely syntactically accepted. Risks/study notes: compare with the `CC` version to localize whether a failure is in predicate inversion or move execution itself.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_ncc_dr_pr.s`
Purpose: tests `IF !CC` conditional transfers across DREG and PREG classes. Symbols/config: staged `CC = ! CC` points deliberately open and close groups of moves, with final checks across both register classes. Dependencies/integration: complements the `IF CC` cross-class file to complete predicate-coverage for mixed register moves. Risks/study notes: this file is especially sensitive to whether `CC` flips happen before or after the intended instruction group.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_ncc_pr_pr.s`
Purpose: `IF !CC` coverage for pointer-register-only conditional moves. Symbols/config: multiple value sets exercise copy chains within `P1`-`P5`, `SP`, `FP` under alternating false/true `CC`. Dependencies/integration: pointer-side mirror of the non-pointer test above. Risks/study notes: because PREG values are repeatedly reused, this doubles as a small sequencing test for conditional execution ordering.

## `sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_dr_and_dr.s`
Purpose: exhaustive-ish regression for 3-operand DREG bitwise `&` combinations, including self-ops, one-against-many, and chained derived values. Symbols/config: repeated `imm32` initializations followed by blocks like `Rk = Rx & Ry`; all results are checked explicitly. Dependencies/integration: serves as a basic ALU truth-table suite for one comp3op family. Risks/study notes: later blocks intentionally feed previously computed results back into new `&` operations, so dataflow correctness matters as much as the boolean op.

## `sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_dr_minus_dr.s`
Purpose: regression for 3-operand DREG subtraction across many source/destination patterns and chaining scenarios. Symbols/config: each block seeds eight registers, performs `Rdst = Ra - Rb`, and checks wraparound two’s-complement results. Dependencies/integration: validates arithmetic datapath and destination selection for comp3op subtraction. Risks/study notes: no flags are checked here, only data results; useful for separating ALU-result bugs from ASTAT bugs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_dr_mix.s`
Purpose: mixes `+`, `-`, `&`, and `|` comp3ops in a single file to ensure opcode family selection stays correct across transitions. Symbols/config: early blocks use one source against many destinations; later micro-blocks show smaller sanity cases. Dependencies/integration: broader ALU smoke test that catches decoder confusion between comp3op subfamilies. Risks/study notes: because operations alternate type within a block, this is a good study file for instruction encoding contrasts.

## `sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_dr_or_dr.s`
Purpose: covers 3-operand DREG bitwise `|` with the same dense matrix style as the `&` test. Symbols/config: repeated register reinitialization, then `Rk = Rx | Ry` or chained compositions, with exact expected bit patterns. Dependencies/integration: one member of the core boolean-op regression set. Risks/study notes: paired reading with the `and`/`xor` files helps distinguish pure opcode issues from source/destination routing bugs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_dr_plus_dr.s`
Purpose: extensive 3-operand DREG addition coverage over many input arrangements and chained additions. Symbols/config: each block reloads values, performs serial `Rdst = Ra + Rb`, and checks modular 32-bit sums. Dependencies/integration: arithmetic counterpart to the boolean comp3op files. Risks/study notes: like the subtraction file, it ignores flags, so any failure points to arithmetic result or operand-order semantics.

## `sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_dr_xor_dr.s`
Purpose: regression for 3-operand DREG `^` behavior, including self-xor zeroing and chained xor patterns. Symbols/config: blocks deliberately alternate between zero-producing self-ops and reuse of derived values to stress datapath stability. Dependencies/integration: completes the basic boolean comp3op set. Risks/study notes: xor chains are handy for detecting hidden writes or stale operands because toggling behavior is easy to reason about.

## `sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_pr_plus_pr_sh1.s`
Purpose: tests pointer-register comp3op addressing form `Pdst = Pa + (Pb << 1)` across many register combinations. Symbols/config: only PREGs/`SP`/`FP` are involved; later blocks intentionally compose outputs into further shifted adds. Dependencies/integration: this is binary-tooling-relevant because it exercises scaled-index style pointer arithmetic encodings. Risks/study notes: values wrap freely in 32 bits, so treat this as address arithmetic, not signed math.

## `sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_pr_plus_pr_sh2.s`
Purpose: same family as the previous file but for `Pdst = Pa + (Pb << 2)`. Symbols/config: identical structure with a different scale factor, including chained multi-step address expressions. Dependencies/integration: ensures decode/execution differs correctly between `<<1` and `<<2` pointer forms. Risks/study notes: useful pair with the `sh1` file when checking instruction-field decoding of scale bits.

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opd_dr_add_i7_n.s`
Purpose: boundary sweep for `Rn += imm7` with negative immediates from `0`/`-1` down to `-64`. Symbols/config: `INIT_R_REGS 0`, then monotonically accumulating updates with exact expected wraparound values. Dependencies/integration: good decode-range test for signed 7-bit immediate addition on DREGs. Risks/study notes: it validates range coverage but not flags; combine with the flags files for full semantics.

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opd_dr_add_i7_p.s`
Purpose: positive-side sweep for `Rn += imm7`, covering `0` through `63` across all DREGs. Symbols/config: same linear accumulation pattern as the negative file, producing easy arithmetic progressions. Dependencies/integration: complements negative imm7 coverage to lock down the full legal immediate range. Risks/study notes: useful as an encoding sanity file because off-by-one decode bugs show up immediately in the progression.

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opd_dr_eq_i7_n.s`
Purpose: tests direct assignment `Rn = imm7` for negative immediates across the full encodable range down to `-64`. Symbols/config: simple batches of assignments followed by `CHECKREG`, with no stateful interactions. Dependencies/integration: validates immediate sign-extension and load-to-DREG semantics. Risks/study notes: very pure decode test; if this fails, look at immediate formation before execution logic.

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opd_dr_eq_i7_p.s`
Purpose: positive half of direct `Rn = imm7` assignment coverage for `0..63`. Symbols/config: same batch style as the negative file. Dependencies/integration: completes DREG immediate-assignment encoding coverage. Risks/study notes: because nothing else is mixed in, this is a clean baseline when debugging immediate decoder regressions.

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opd_flags.S`
Purpose: exhaustive DREG `+= imm7` flag-behavior regression for `AZ`, `AN`, `AC0`, and overflow bits on `R0`-`R7`. Symbols/config: uses `test.h` masks like `_AZ`, `_AN`, `_AC0`, `_V`, `_V_COPY`, `_VS`, and carefully selected seeds such as `0xffffffff`, `0x7fffffff`, and `0x80000000`. Dependencies/integration: this is a primary oracle for ASTAT behavior of immediate add, not just value computation. Risks/study notes: exact flag combinations are the whole point; any simulator optimization that collapses flags incorrectly will show here.

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opd_flags_2.S`
Purpose: second flag-focused immediate-add regression, but varying addends across registers (`±2`, `±3`, etc.) instead of mostly `±1`. Symbols/config: same `test.h` flag masks, same seed classes, but broader imm7 magnitudes. Dependencies/integration: complements `c_compi2opd_flags.S` by proving flags are correct beyond the smallest increments. Risks/study notes: this is especially useful for carry/overflow bugs that only appear with larger low-half transitions.

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opp_pr_add_i7_n.s`
Purpose: negative imm7 addition sweep for pointer registers `P1`-`P5`, `SP`, and `FP`. Symbols/config: `INIT_P_REGS 0`, pointer arithmetic via `+= -n`, and explicit checks after each batch. Dependencies/integration: pointer-side companion to the DREG immediate-add tests, but without ASTAT validation. Risks/study notes: important for address-generation decode coverage; note `P0` is intentionally absent.

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opp_pr_add_i7_p.s`
Purpose: positive imm7 addition coverage for pointer registers, stepping through the legal positive range in batches. Symbols/config: only PREGs plus `FP` are touched; results form simple ascending sequences. Dependencies/integration: positive-side complement of the previous pointer-immediate-add file. Risks/study notes: useful when validating pointer immediate arithmetic independently from DREG flag logic.

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opp_pr_eq_i7_n.s`
Purpose: direct assignment of negative imm7 values into pointer registers and `R0`, spanning down to `-64`. Symbols/config: simple `Pn = -k` batches, with `R0` included as a control/reference in the first slot. Dependencies/integration: checks immediate sign-extension for pointer assignment forms. Risks/study notes: because values are written, not added, this cleanly isolates immediate decode from prior register state.

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opp_pr_eq_i7_p.s`
Purpose: direct assignment of positive imm7 values into pointer registers across the legal positive range. Symbols/config: includes one `R0 = 32` checkpoint among mostly PREG assignments. Dependencies/integration: positive counterpart to the negative pointer-assignment coverage. Risks/study notes: the mixed `R0` write is a small cross-check that immediate decode is consistent across register classes.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dagmodik_lnz_imgebl.s`
Purpose: tests DAG immediate modify instructions with nonzero length (`L!=0`) in the wrap case where `I + step >= B + L`. Symbols/config: initializes `I*`, `B*`, `L*`, `M*`, then uses repeated `I += 2/4` and `I -= 2/4` to observe wraparound. Dependencies/integration: core simulator regression for circular-buffer addressing with literal increments, not register increments. Risks/study notes: study this file for wrap math; the expected values show how the hardware folds addresses back into the `[B, B+L)` window.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dagmodik_lnz_imltbl.s`
Purpose: DAG immediate-modify coverage for `L!=0` when `I + step < B`, forcing wrap from below the base. Symbols/config: same `I/B/L/M` setup style, but bases and lengths are chosen to test underflow-style circular behavior. Dependencies/integration: complements the `>= B+L` file to cover the opposite wrap direction. Risks/study notes: useful when the simulator gets one wrap direction right and the other wrong.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dagmodik_lz_inc_dec.s`
Purpose: verifies that with `L=0` DAG immediate increments/decrements behave as plain linear address updates without circular wrapping. Symbols/config: only `I*` and `M*` matter here; the file alternates `+= 2/4` and `-= 2/4`. Dependencies/integration: baseline DAG behavior test for the non-circular case. Risks/study notes: this is the control case for the other DAG tests; if this fails, circular math is not the first place to look.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dagmodim_lnz_imgebl.s`
Purpose: tests DAG modify-by-`M` with `L!=0` when `I + M >= B + L`, including `BREV` variants. Symbols/config: uses register-based increments `I += Mx`, decrements `I -= Mx`, and bit-reverse addressing forms `(BREV)`. Dependencies/integration: higher-coverage circular-buffer regression because it combines register modifiers with address-mode variants. Risks/study notes: `BREV` makes this file valuable for binary-tooling and simulator backends that special-case addressing modes.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dagmodim_lnz_imltbl.s`
Purpose: register-modifier DAG test for `L!=0` and the under-base wrap case `I + M < B`, again including `BREV`. Symbols/config: distinct `B/L/M` values make the wrap path obvious in the checked addresses. Dependencies/integration: underflow-side complement to the previous `dagmodim` file. Risks/study notes: a strong study file for understanding how `BREV` interacts with circular addressing instead of acting as an independent transform.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dagmodim_lz_inc_dec.s`
Purpose: linear `I += M` / `I -= M` DAG behavior with `L=0`, plus `BREV` forms. Symbols/config: seeds `I*` with nontrivial high bits to show full-width arithmetic, then checks post-update addresses after normal and bit-reverse modes. Dependencies/integration: baseline for non-circular register-modifier addressing. Risks/study notes: helpful when diagnosing whether a bug is in circular wrap logic or in the raw `M` add/subtract path.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_a0_pm_a1.s`
Purpose: small accumulator ALU regression for `A0 += A1` and `A0 -= A1`, mixing plain and `(W32)` forms and exporting `A0.w` to DREGs. Symbols/config: uses `A0`, `A1`, `R5`, `R6`, and alternating accumulator sources loaded from `R0`-`R2`. Dependencies/integration: tests accumulator arithmetic semantics rather than DREG ALU. Risks/study notes: `(W32)` variants are key here; they can differ from full-precision accumulator behavior in subtle ways.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_a0a1s.s`
Purpose: checks basic accumulator move/convert semantics: loading `A0/A1` from DREGs, zeroing, saturating with `(S)`, copying between accumulators, and reading back via `.w`. Symbols/config: heavy use of `A0 = Rn`, `A0 = A0 (S)`, `Rk = A0.w`. Dependencies/integration: foundational accumulator-state test for the DSP ALU subset. Risks/study notes: good starter file for understanding accumulator representations before reading more complex ALU or MAC tests.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_a_abs_a.s`
Purpose: validates accumulator absolute-value operations, including moving the absolute result between `A0` and `A1`. Symbols/config: `A0 = ABS A0`, `A1 = ABS A0`, and readback through `A?.w`. Dependencies/integration: focused regression for unary accumulator abs semantics. Risks/study notes: only one negative seed is used, so this is precise but narrow.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_a_neg_a.s`
Purpose: accumulator unary negation counterpart to the abs test, checking repeated `-A` application and cross-accumulator copies. Symbols/config: `A0 = - A0`, `A1 = - A0`, then `R1/R2 = A?.w`. Dependencies/integration: confirms unary negate on accumulators and sign inversion round-tripping. Risks/study notes: useful to compare directly against the abs file because both rely on the same initial negative seed.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_aa_absabs.s`
Purpose: dual-accumulator instruction coverage for `A1 = ABS A1, A0 = ABS A0`. Symbols/config: both accumulators are loaded first, then transformed in parallel and read back twice. Dependencies/integration: exercises paired DSP32 ALU issue semantics rather than single-accumulator forms. Risks/study notes: because both lanes are updated together, this can catch lane-crossing or scheduling bugs absent in unary tests.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_aa_negneg.s`
Purpose: dual-accumulator negation test for `A1 = -A1, A0 = -A0`, including double application to recover the original values. Symbols/config: parallel accumulator updates followed by `A?.w` checks. Dependencies/integration: pair-lane version of the unary negate regression. Risks/study notes: a good file for confirming that the two accumulator lanes are independent yet correctly issued together.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_abs.s`
Purpose: DREG unary `ABS` coverage over direct and transitive use cases, including a second block that applies `ABS` to values loaded from other registers. Symbols/config: `Rn = ABS Rm` only; no flag checks. Dependencies/integration: basic datapath regression for non-`(V)` absolute value semantics. Risks/study notes: this is a value-only oracle; compare with `absabs.s` for packed/variant behavior.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_absabs.s`
Purpose: tests `ABS` with `(V)` modifier, which appears to act on halfword lanes rather than the whole 32-bit signed value. Symbols/config: `Rn = ABS Rm (V)` across several source patterns, then repeated use through different register routes. Dependencies/integration: important variant-specific regression for DSP ALU absolute operations. Risks/study notes: do not read this as the same semantic as plain `ABS`; the checked outputs show lane-oriented behavior.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_alhwx.s`
Purpose: validates accumulator low/high word and extension-field manipulation via `A0.L`, `A0.H`, `A0.x`, and matching reads back into DREG halves/full words. Symbols/config: uses both `A0` and `A1`, with `.w` and `.x` projections and mixed signed/zero-extended effects. Dependencies/integration: low-level accumulator field-layout regression. Risks/study notes: this is a good study file for understanding how accumulator subfields map into DREG reads and writes.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_awx.s`
Purpose: mixed accumulator read/write test covering `.L/.H/.x`, accumulator arithmetic result moves like `R5 = ( A0 += A1 )`, and packed halfword exports. Symbols/config: uses `A0`, `A1`, `.w`, `.x`, and combined forms returning ALU results directly into registers. Dependencies/integration: broader accumulator datapath regression than `alhwx.s`. Risks/study notes: several expected values depend on saturating accumulator result paths, so this file is useful when direct accumulator-return instructions misbehave.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_byteop1ew.s`
Purpose: covers byte-lane DSP operations `BYTEOP1P`, `BYTEOP16P`, and `BYTEOP16M` with modifiers `(R)`, `(T)`, and paired-result forms. Symbols/config: important operators are `(Rdst1, Rdst2) = BYTEOP16* (...)`, exercising byte-parallel arithmetic/packing semantics. Dependencies/integration: significant for simulator byte-lane execution and instruction decoding. Risks/study notes: this file is dense and variant-heavy; best used as an opcode-family reference rather than a first introduction.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_byteop2.s`
Purpose: verifies `BYTEOP2P` in its rounding and top/low-half modes: `(RNDL)`, `(RNDH)`, `(TL)`, `(TH)`, plus `(R)` reversed forms. Symbols/config: outputs are arranged so lane placement differences are visible in checked constants. Dependencies/integration: another byte-lane SIMD-style ALU regression. Risks/study notes: modifiers are the important study target here; the same source tuple produces intentionally different packing positions.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_byteop3.s`
Purpose: tests `BYTEOP3P` low/high mask-generation behavior over two source-pair orderings. Symbols/config: only `(LO)` and `(HI)` forms are used, producing characteristic `0x00FF...`/`0xFF00...` patterns. Dependencies/integration: compact regression for byte-wise compare/select style logic. Risks/study notes: easy-to-read outputs make this a useful sanity test when byte-lane predicates break.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_bytepack.s`
Purpose: validates `BYTEPACK` packing of selected byte lanes from two source DREGs into one destination. Symbols/config: multiple blocks vary the source pair while keeping the expectation pattern obvious in byte positions. Dependencies/integration: essential for byte-permutation support in the simulator. Risks/study notes: because `BYTEPACK` is pure data rearrangement, failures here usually indicate lane-order bugs rather than arithmetic issues.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_byteunpack.s`
Purpose: tests `BYTEUNPACK` into register pairs, with and without `(R)`, from both `R1:0` and `R3:2` source tuples. Symbols/config: paired destinations `(Ra, Rb) = BYTEUNPACK ...` are the key feature, making lane extraction observable. Dependencies/integration: complementary inverse-style coverage to `bytepack`. Risks/study notes: good for tracing endianness/lane-order assumptions in the implementation.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_disalnexcpt.s`
Purpose: verifies `DISALGNEXCPT` behavior by performing misaligned word loads through incrementing and decrementing `I*` pointers into packed `.data` tables. Symbols/config: uses `loadsym`, `P0 += 1`, `I0`-`I3`, post-increment/decrement memory forms `[I++]`/`[I--]`, and large in-file data sections `DATA1`-`DATA6`. Dependencies/integration: this is both an instruction test and a memory-subsystem regression for misalignment handling. Risks/study notes: the embedded data tables are part of the oracle; any loader, endianness, or misalignment bug will surface as wrong assembled words.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_max.s`
Purpose: tests whole-register `MAX` over many signed value combinations and chaining patterns. Symbols/config: `Rn = MAX ( Ra , Rb )` only, with later blocks reusing computed values in new comparisons. Dependencies/integration: signed max datapath regression for DSP32 ALU DREG ops. Risks/study notes: no `(V)` modifier here, so use it as the baseline before the packed-lane variant.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_maxmax.s`
Purpose: `MAX (V)` variant coverage, where comparisons act on halfword/packed semantics rather than plain 32-bit signed order. Symbols/config: every op uses `(V)`, and expected values often combine halves from different operands. Dependencies/integration: variant-specific regression critical for packed DSP compare instructions. Risks/study notes: outputs are less intuitive than plain `MAX`; study alongside `max.s` to see the semantic shift.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_min.s`
Purpose: whole-register signed `MIN` counterpart to `max.s`, again across many sign patterns and chained uses. Symbols/config: pure `MIN` operations with explicit result checks. Dependencies/integration: baseline signed minimum regression. Risks/study notes: pair with `MAX` files to confirm operand ordering and signedness assumptions.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_minmin.s`
Purpose: packed/variant `MIN (V)` regression mirroring `maxmax.s`. Symbols/config: `(V)` is present on all `MIN` instructions, and expected results show lane-wise selection effects. Dependencies/integration: important for simulators that distinguish scalar and packed compare-min instructions. Risks/study notes: lane packing can make results non-obvious; use this as an oracle, not as a quick mental-check file.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_mix.s`
Purpose: broad DSP32 ALU smoke test mixing scalar and packed adds/subtracts, saturating and nonsaturating modes, dual-halfword ops, `MAX/MIN/ABS`, rounding modes, accumulator moves, and accumulator arithmetic. Symbols/config: important modifiers include `(NS)`, `(S)`, `(SCO)`, `(CO)`, `(RND12)`, `(RND20)`, `(RND)`, `(V)`, and accumulator returns like `R4 = ( A0 += A1 )`. Dependencies/integration: this is one of the highest-value integration files because it crosses many DSP32 ALU subfeatures in one flow. Risks/study notes: because it mixes flag-affecting and non-flag operations, a failure may come from earlier state corruption; study in smaller chunks if debugging.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_r_lh_a0pa1.s`
Purpose: checks forms where the result of `(A0 += A1)` is written directly to full DREGs or specific halves (`R0.L`, `R0.H`, etc.). Symbols/config: accumulator pair `A0/A1` is seeded from DREGs, then the returned arithmetic result is captured in multiple destination widths. Dependencies/integration: focused test for accumulator-result forwarding into the register file. Risks/study notes: useful for verifying destination-half selection separately from accumulator arithmetic correctness.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_r_negneg.s`
Purpose: DREG unary negation with `(V)` coverage, including repeated sign flips and transitive application through different destination registers. Symbols/config: every instruction is `Rn = - Rm (V)`. Dependencies/integration: packed/variant negate regression for DSP32 ALU DREG operations. Risks/study notes: because negation is repeatedly chained, this file can expose lane saturation or sign-handling bugs quickly.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rh_m.s`
Purpose: tests halfword-destination subtraction forms, mostly writing `Rn.H = ... (NS)` with many source-half combinations and a final saturating mini-block. Symbols/config: low-half/high-half interactions are central; the last two blocks introduce `(S)` to force saturation behavior. Dependencies/integration: verifies halfword lane routing and arithmetic mode selection in DSP32 ALU. Risks/study notes: the file is excellent for learning which source half each syntax variant consumes.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rh_p.s`
Purpose: addition counterpart to `rh_m.s`, stressing `Rn.H`/`Rn.L` halfword writes with nonsaturating and saturating packed adds. Symbols/config: most ops are `... + ... (NS)` with final blocks using `(S)` and mixed lane destinations. Dependencies/integration: another precise lane-routing regression for halfword ALU forms. Risks/study notes: compare directly with `rh_m.s` to isolate whether a problem is in add/sub arithmetic or halfword selection.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rh_rnd12_m.s`
Purpose: tests halfword subtraction with the `(RND12)` rounding modifier across many source configurations and some chained custom sequences. Symbols/config: the signature form is `Rn.H = Ra - Rb (RND12)`, often saturating to `0x7fff`/`0x8000` in the checked results. Dependencies/integration: variant-specific regression for rounded halfword arithmetic. Risks/study notes: rounding plus halfword extraction makes this one of the less intuitive ALU files; it is best treated as a golden-output reference.
