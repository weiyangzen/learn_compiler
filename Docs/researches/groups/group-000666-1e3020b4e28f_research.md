## `sources/binutils-gdb/sim/testsuite/pru/carry.s`
Purpose: exhaustive PRU ALU carry/borrow regression for `add`/`adc`, `sub`/`suc`, `rsb`/`rsc` across 32/16/8-bit destination and source subregister modes. Key symbols are macros `test1` and `test_seq`, which preload registers, chain flag-dependent ops, and compare against exact expected results; it depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/pru/testutils.inc) for `start/pass/fail`. Integration role is simulator semantic coverage for carry propagation, especially mixed-width and consecutive-instruction cases; risk is that flag behavior is only observed indirectly through result values, so a simulator could still mishandle hidden status state not exposed by these sequences.

## `sources/binutils-gdb/sim/testsuite/pru/dmem-zero-pass.s`
Purpose: checks that a PRU DMEM read from address `0` succeeds under default simulator settings. It is minimal: `ldi r1, 0`, `lbbo &r2, r1, 0, 4`, then `pass`, relying entirely on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/pru/testutils.inc). Study note: this pairs with the trap variant to document that null-deref behavior is configuration-driven, not architectural in the test itself.

## `sources/binutils-gdb/sim/testsuite/pru/dmem-zero-trap.s`
Purpose: validates the same null DMEM access as `dmem-zero-pass.s`, but under `# sim: --error-null-deref` it must fault with the declared output. Important configuration is entirely in test metadata comments (`# xerror`, `# output`) plus the same `lbbo` sequence. Integration role is negative-path simulator option coverage; risk is that the assembly body alone does not distinguish pass/trap behavior, so the harness metadata is part of the executable spec.

## `sources/binutils-gdb/sim/testsuite/pru/dram.s`
Purpose: exercises PRU DRAM/data-memory operations and block register helpers: `fill`, `zero`, `lbbo`, and `sbbo`. Important symbols are `testarray` data, `r20`-`r23` as load/store targets, and the `F:` fail label used for byte-precise assertions after partial loads and stores; it depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/pru/testutils.inc). Risks/study: partial-length `lbbo` expectations are subtle, especially “should not have been loaded” bytes and cross-register spillover, so this is a good reference for simulator byte-lane semantics.

## `sources/binutils-gdb/sim/testsuite/pru/jmp.s`
Purpose: verifies PRU call/return and indirect jump behavior. Key symbols are `func1`, `%pmem(1f)` for code-address materialization, and post-call register check `r10 == 11`; it integrates basic control-flow semantics with [`testutils.inc`](sources/binutils-gdb/sim/testsuite/pru/testutils.inc). Risk is narrow coverage: it proves happy-path linkage and indirect `jmp r0`, not stack corruption or misaligned targets.

## `sources/binutils-gdb/sim/testsuite/pru/lmbd.s`
Purpose: tests PRU `lmbd` leading-most-bit-detect semantics over 32-bit, 16-bit, and 8-bit operands. Important registers are `r14`-`r17` as canonical patterns and immediate/register third operands (`0`, `1`, `r15`); the fail path is a single label `2:`. Study note: this file is the clearest visible specification here for `lmbd` return conventions on all-zero/all-one-like inputs (`31`/`32` edge cases).

## `sources/binutils-gdb/sim/testsuite/pru/loop-imm.s`
Purpose: checks PRU `loop` using an immediate trip count. The body proves that the looped instructions run 10 times while surrounding instructions run once, with `r25`, `r26`, and `r27` acting as counters. Risk is scope: it tests normal positive immediate counts only.

## `sources/binutils-gdb/sim/testsuite/pru/loop-reg.s`
Purpose: same control-flow test as `loop-imm.s`, but the trip count comes from register `r28`. Dependencies and integration are identical except it adds register-source decoding coverage for `loop`. Study note: compare with `loop-zero.s` to understand zero-count semantics.

## `sources/binutils-gdb/sim/testsuite/pru/loop-zero.s`
Purpose: verifies that `loop` with register count `0` executes zero iterations. Important symbols are `r25` as the zero trip count and `r27`/`r28` as untouched-body proofs. Integration role is an edge-case guard against off-by-one loop hardware/simulator implementations.

## `sources/binutils-gdb/sim/testsuite/pru/mul.s`
Purpose: covers PRU multiply and multiply-accumulate behavior, including pipeline timing and 64-bit results fetched through `xin`. Important configuration is implicit in special-register/I/O use: `r28`/`r29` are operands, `xin/xout 0,...` interact with the multiplier/MAC unit, and `qbne32` from [`testutils.inc`](sources/binutils-gdb/sim/testsuite/pru/testutils.inc) checks 32-bit halves. Risk/study: this is as much a timing/pipeline test as an arithmetic test, so it is valuable when inspecting simulator staging bugs.

## `sources/binutils-gdb/sim/testsuite/pru/subreg.s`
Purpose: checks PRU subregister addressing and carry interaction when mixing `.b0`, `.b1`, and word fields. Key symbols are the two short arithmetic sequences on `r0`, proving both subfield extraction and follow-on `adc` behavior. Risk is narrow byte/word coverage, but it is a compact reference for aliasing rules within a 32-bit register.

## `sources/binutils-gdb/sim/testsuite/pru/testutils.inc`
Purpose: common PRU test harness. Important macros are `start` (defines `_start`, `__pass`, `__fail`, inline data strings, and `__main_test` entry), syscall-style helpers `system_call`, `write`, `exit`, and comparison helper `qbne32`; integration-wise every PRU test `.include`s this file and relies on its `halt`-based libgloss syscall convention. Risks/study: the harness is architecture-specific ABI glue, so any simulator/harness mismatch in syscall numbers or DRAM/VMA assumptions will invalidate many tests at once.

## `sources/binutils-gdb/sim/testsuite/riscv/c-ext.s`
Purpose: basic RISC-V compressed-extension smoke test for loads/stores, arithmetic, logic, shifts, jumps, and compressed branches. Important configuration lives in metadata comments (`mach`, `sim(...): --model RV32IC/RV64IC`, linker and assembler `-march`/`-m` flags) and it depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/riscv/testutils.inc) for startup and pass/fail output. Risk is breadth over depth: it proves decode/execute of representative `c.*` ops, not corner cases like illegal encodings or sign-extension subtleties.

## `sources/binutils-gdb/sim/testsuite/riscv/jalr.s`
Purpose: regression for `jalr` read-before-write behavior when source and destination are both `a0`. The labels `bad_dest` and `good_dest` encode the hazard: an incorrect simulator that overwrites `a0` too early will land at `bad_dest`. This is a narrowly targeted but high-value integration test for execution ordering.

## `sources/binutils-gdb/sim/testsuite/riscv/m-ext.s`
Purpose: ensures RV32/RV64 M-extension instructions execute without faults. Important configuration is `.option arch, +m`; the test intentionally ignores result values and only reaches `pass` if all instructions decode and retire. Risk: good for availability, weak for correctness.

## `sources/binutils-gdb/sim/testsuite/riscv/pass.s`
Purpose: minimal liveness test that the simulator can start and reach `pass`. It depends only on the RISC-V `start`/`pass` macros. Study note: useful as a harness sanity check rather than ISA coverage.

## `sources/binutils-gdb/sim/testsuite/riscv/testutils.inc`
Purpose: common RISC-V startup and syscall-output macros. Important symbols are `start` (sets `_start` and `gp` with `norelax`), `pass`, `fail`, and `exit`; it uses Linux-like `ecall` numbers `64` for write and `93` for exit. Risk: `fail` prints `"fail\n"` but then invokes `exit 0`, so status-based failure detection is intentionally or accidentally weaker than output-based detection.

## `sources/binutils-gdb/sim/testsuite/sh/add.s`
Purpose: SH add-instruction coverage for register-register and immediate forms. Important macros come from [`testutils.inc`](sources/binutils-gdb/sim/testsuite/sh/testutils.inc): `set_grs_a5a5`, `assertreg`, and register-preservation checks; integration role is arithmetic correctness plus “unchanged register” discipline. Risk: only simple positive operands are used.

## `sources/binutils-gdb/sim/testsuite/sh/and.s`
Purpose: tests SH `and`, immediate `and`, and byte-memory `and.b`. Important symbols are `_x/_y` data, `x`/`y` pointers, and progression from register ALU to `GBR`-relative memory update. Study note: `and.b #imm,@(r0,GBR)` is one of the few places here where memory and T-bit-adjacent behavior meet.

## `sources/binutils-gdb/sim/testsuite/sh/bandor.s`
Purpose: checks DSP-era SH `band.b`/`bor.b` bit-memory ops and T-bit results across multiple byte offsets. Important configuration is `# mach: all` with optional `-dsp`; the test relies on `sett`, `bf8k`, and `assertreg`. Risk: it validates success/failure through control flow, so debugging a failure requires mapping specific offset/bit combinations back to the long sequence.

## `sources/binutils-gdb/sim/testsuite/sh/bandornot.s`
Purpose: companion to `bandor.s` for `bandnot.b` and `bornot.b`. It exercises both data mutation and T-bit polarity using alternating `bt8k`/`bf8k`. Study note: this is useful for distinguishing “bit test result” semantics from “stored byte result” semantics in the simulator.

## `sources/binutils-gdb/sim/testsuite/sh/bclr.s`
Purpose: validates `bclr.b` on memory and `bclr` on registers by clearing every bit position in sequence. Important symbols are `_x` initialized to all ones and repeated `assertmem`/`assertreg` checkpoints. Risk: extremely deterministic but repetitive; failures usually pinpoint an exact bit position or addressing mode.

## `sources/binutils-gdb/sim/testsuite/sh/bld.s`
Purpose: tests `bld.b` and `bld`, which load a selected bit into the T flag without modifying the source. Important integration is via `bf8k`/`bt8k` branches and preserved-register checks. Study note: this file is primarily about condition-code semantics, not data movement.

## `sources/binutils-gdb/sim/testsuite/sh/bldnot.s`
Purpose: same pattern as `bld.s`, but for inverted-bit load `bldnot`. Key coverage is T-bit inversion across all byte positions in memory. Risk is low breadth beyond flag semantics; there is no mixed addressing or data mutation path.

## `sources/binutils-gdb/sim/testsuite/sh/bset.s`
Purpose: validates bit set instructions for both memory bytes and registers. Important symbols are `_x` initialized to zero and the monotonic `assertmem`/`assertreg` sequence up to all bits set. Integration role is exact bit-manipulation correctness for both operand classes.

## `sources/binutils-gdb/sim/testsuite/sh/bst.s`
Purpose: tests `bst.b`/`bst`, which store the T flag into a bit position. Important setup is `sett` to force T=true and then repeated writes into zeroed memory/register state. Study note: compare with `bset.s`; this file proves the instruction sources the flag, not a hardcoded `1`.

## `sources/binutils-gdb/sim/testsuite/sh/bxor.s`
Purpose: checks `bxor.b` bit toggling on memory along with T-flag behavior. Important symbols are `_x` and the alternating expected branch outcomes after each toggle. Risk: it does not validate the final memory image directly, only the per-step T results and preserved registers.

## `sources/binutils-gdb/sim/testsuite/sh/clip.s`
Purpose: covers `clips.b`, `clipu.b`, `clips.w`, and `clipu.w` saturation/clipping behavior on preloaded `0xa5a5a5a5`. Important integration comes from the harness’s known-register pattern, which makes the clipped outputs predictable (`0xffffff80`, `0xff`, `0xffff8000`, `0xffff`). Study note: useful reference for signed vs unsigned saturation endpoints.

## `sources/binutils-gdb/sim/testsuite/sh/div.s`
Purpose: exercises SH `divs` and `divu`, including divide-by-zero and signed overflow. Important symbols are the staged labels (`divs_1`, `divs_0`, `divs_o`, etc.), `movi20`/`shad` setup for `0x80000000`, and exact quotient expectations. Risk/study: this file documents simulator policy for exceptional arithmetic (`0x7fffffff`/`0xffffffff` saturation-style results) rather than traps.

## `sources/binutils-gdb/sim/testsuite/sh/dmxy.s`
Purpose: tests DSP mode bits manipulated by `setdmx`, `setdmy`, and `clrdmxy`. Important assertions are direct SR bit checks (`0x400`, `0x800`) from the harness. Integration role is control-register semantic coverage for DSP execution mode.

## `sources/binutils-gdb/sim/testsuite/sh/fabs.s`
Purpose: checks `fabs` in both single and double precision. Important symbols are `single_prec`, `double_prec`, bank-sensitive FPR setup, and integer-style float assertions via harness macros. Risk: narrow numeric set (`0`, `±1`), but good coverage of mode switching and `dr` register handling.

## `sources/binutils-gdb/sim/testsuite/sh/fadd.s`
Purpose: basic `fadd` coverage for single and double precision. Important symbols are `double_prec`, `_s2d`-style conversion sequence, and exact integer-equivalent assertions after addition. Study note: the double test also validates `fcnvsd`/`fcnvds` interplay indirectly.

## `sources/binutils-gdb/sim/testsuite/sh/fail.s`
Purpose: harness-level failure-path test. Important metadata declares expected `fail\n` output and status `1`, while the body is just `start` then `fail`. Integration role is validating that the SH harness itself reports failures correctly.

## `sources/binutils-gdb/sim/testsuite/sh/fcmpeq.s`
Purpose: tests floating-point equality comparisons in single and double precision. Important symbols are the staged labels proving equal vs unequal cases and mixed use of `single_prec`/`double_prec` to build `2.0`. Risk is that NaN behavior is not covered.

## `sources/binutils-gdb/sim/testsuite/sh/fcmpgt.s`
Purpose: tests floating-point greater-than comparisons in single and double precision. Important structure mirrors `fcmpeq.s`, but branch expectations encode strict ordering rather than equality. Study note: good for verifying condition-code setting without needing memory side effects.

## `sources/binutils-gdb/sim/testsuite/sh/fcnvds.s`
Purpose: verifies double-to-single conversion via `fcnvds dr0, fpul`. Important symbols are `x: .double 5.0`, pointer `ax`, and `fr2` as the converted single-precision landing point. Risk: only one exact integer-valued double is used, so rounding edge cases are untested.

## `sources/binutils-gdb/sim/testsuite/sh/fcnvsd.s`
Purpose: validates single-to-double conversion and round-trip back to single. Important flow is `fldi1 -> fpul -> fcnvsd -> fcnvds -> fr1`, followed by an equality compare with the original `fr0`. Integration role is conversion-path correctness across FPSCR modes.

## `sources/binutils-gdb/sim/testsuite/sh/fdiv.s`
Purpose: tests floating division in single and double precision, including divide-by-zero producing `+INF`. Important symbols are exact hex assertion `0x7f800000` for single infinity and the `(1/2)+(1/2)=1` construction. Risk/study: NaN, negative infinity, and denormal behavior are not exercised.

## `sources/binutils-gdb/sim/testsuite/sh/fipr.s`
Purpose: exercises SH vector inner-product `fipr` and special-value propagation. Important symbols are vector registers `fv0`/`fv8`, expected accumulation into `fr11`, and hand-crafted `inf`/`qnan`/`snan` constants in data. Risks: comments note unimplemented/disabled negative-NaN handling, so this test is partly documentation of simulator incompleteness.

## `sources/binutils-gdb/sim/testsuite/sh/fldi0.s`
Purpose: verifies `fldi0` only affects targeted single-precision registers. Important structure alternates even registers loaded with zero while odd registers remain at the `0xa5a5a5a5` pattern from the harness. Integration role is simple decode/write-mask correctness.

## `sources/binutils-gdb/sim/testsuite/sh/fldi1.s`
Purpose: companion to `fldi0.s` for `fldi1`. It confirms only selected odd FPRs become `1.0` while untouched registers preserve the harness pattern. Study note: together, `fldi0.s` and `fldi1.s` are good minimal references for FPR initialization op semantics.

## `sources/binutils-gdb/sim/testsuite/sh/flds.s`
Purpose: tests transfer between `fr` and `fpul` using `flds`/`fsts`. Important symbols are the zero and one cases, both checked via `fcmp/eq` round trips. Risk: only scalar transfer semantics are covered, not exceptional FPSCR interactions.

## `sources/binutils-gdb/sim/testsuite/sh/float.s`
Purpose: validates integer-to-float conversion with `float` for positive and negative values in single and double precision. Important symbols are `fpul` as source, arithmetic construction of expected `3.0`/`-3.0`, and repeated precision-mode toggles. Study note: this is a good reference for signed integer conversion semantics rather than rounding edge cases.

## `sources/binutils-gdb/sim/testsuite/sh/fmac.s`
Purpose: covers fused-ish multiply-accumulate instruction `fmac` over simple algebraic identities. Important structure uses combinations with `0.0` and `1.0` to prove source/destination roles. Risk: no precision-stress cases; coverage is semantic shape, not IEEE nuance.

## `sources/binutils-gdb/sim/testsuite/sh/fmov.s`
Purpose: broad SH floating move test matrix across `fr`, `dr`, `xd`, direct register copies, memory transfers, pre-decrement, post-increment, and indexed forms. Important symbols are the local `init` macro, repeated `sz_32`/`sz_64` and precision toggles, and several `FIXME` comments including use of a “reserved memory location” at `0x2800`. Risk: high coverage, but some addressing-mode cases are still explicitly untested.

## `sources/binutils-gdb/sim/testsuite/sh/fmul.s`
Purpose: tests floating multiplication in single and double precision. Important symbols are helper macros `init`/`dinit` and exact assertions for `0*0`, `0*1`, `1*1`, and `2*1`. Integration role is basic FP ALU coverage with explicit double-precision setup.

## `sources/binutils-gdb/sim/testsuite/sh/fneg.s`
Purpose: checks floating negation for `0.0`, `1.0`, and double-negation identity in single and double precision. Important structure builds `-1.0` via arithmetic for comparison instead of raw bit constants. Risk: no NaN or signed-zero distinction coverage.

## `sources/binutils-gdb/sim/testsuite/sh/fpchg.s`
Purpose: validates `fpchg` toggling the FPSCR bank/format control bit `0x80000`. Important symbols are repeated `sts fpscr, r0` snapshots and preservation checks for GPR/FPR state. Integration role is control-register mutation rather than arithmetic behavior.

## `sources/binutils-gdb/sim/testsuite/sh/frchg.s`
Purpose: checks `frchg` toggling the FPSCR register-bank bit `0x200000`. It is structurally identical to `fpchg.s` but targets a different control bit. Study note: useful when separating bank switching bugs from precision/size mode bugs.

## `sources/binutils-gdb/sim/testsuite/sh/fsca.s`
Purpose: tests `fsca` sine/cosine table lookup across canonical quarter-turn angles. Important data are `plus_90`, `minus_180`, etc., and metadata `# xerror: test hasn't been run in a long time`, which flags the test as stale. Risk: stale status plus exact integer expectations make this a high-value but potentially brittle reference.

## `sources/binutils-gdb/sim/testsuite/sh/fschg.s`
Purpose: validates `fschg` toggling FPSCR bit `0x100000`. Like `fpchg.s`/`frchg.s`, it is a control-state test with preserved-register checks. Integration role is ensuring simulator bookkeeping around FP mode bits is correct.

## `sources/binutils-gdb/sim/testsuite/sh/fsqrt.s`
Purpose: checks square root in single and double precision for `0`, `1`, and `4`. Important structure uses repeated doubling to construct `4.0` and integer-valued assertions after `fsqrt`. Risk: negative inputs and non-perfect squares are not covered.

## `sources/binutils-gdb/sim/testsuite/sh/fsrra.s`
Purpose: tests reciprocal square root approximation instruction `fsrra` on `0`, `1`, and `4`. Important metadata again marks it stale (`# xerror: test hasn't been run in a long time`), and the test treats `1/sqrt(0)` as `+INF`. Risk/study: exact equality expectations may be optimistic for an approximation-style instruction, so simulator model precision matters.

## `sources/binutils-gdb/sim/testsuite/sh/fsub.s`
Purpose: basic floating subtraction coverage in single and double precision. Important cases are `0-0`, `1-0`, `1-1`, and `0-1`, with expected `-1.0` built using `fneg`. Integration role is complementary to `fadd.s` with straightforward condition-free result checks.

## `sources/binutils-gdb/sim/testsuite/sh/ftrc.s`
Purpose: validates float-to-integer truncation for positive and negative fractional inputs in single and double precision. Important symbols are manually constructed `±1.5` values and `fpul` result extraction into GPRs. Study note: this is specifically truncation-toward-zero coverage, not rounding.

## `sources/binutils-gdb/sim/testsuite/sh/ldrc.s`
Purpose: tests DSP loop-count register control via `setrc`, `ldrc`, and corresponding `rs`/`re` preservation. Important symbols are labels `lstart`/`lend`, `get_sr` masking of the RC field, and the subtle expectation that `ldrc` sets bit 0 in `re`. Risk: behavior around `re+1` is architecture-specific and easy to regress.

## `sources/binutils-gdb/sim/testsuite/sh/loop.s`
Purpose: comprehensive SH DSP loop-control test using `ldrs`, `ldre`, `setrc`, and `ldrc` across loop bodies of varying lengths. Important symbols are the many labeled loop boundaries (`Loop1_*`, `Loopn_*`, `Loop1e_*`, etc.) and exact post-loop register deltas. Integration role is strong semantic coverage of hardware loop start/end programming; risk is complexity, since a single failure may stem from RC, RS/RE, or loop-body boundary handling.

## `sources/binutils-gdb/sim/testsuite/sh/macl.s`
Purpose: tests `mac.l` accumulation and post-increment addressing. Important symbols are priming `MACL/MACH` to `1` via `dmulu.l`, source arrays `four00/four12`, and pointer checks after `@r0+`/`@r1+`. Study note: it documents that `mac.l` accumulates into existing MAC state, not a fresh zero.

## `sources/binutils-gdb/sim/testsuite/sh/macw.s`
Purpose: same pattern as `macl.s`, but for 16-bit `mac.w`. Important differences are word-sized arrays and post-increment of `+2` instead of `+4`. Integration role is width-specific MAC coverage.

## `sources/binutils-gdb/sim/testsuite/sh/mov.s`
Purpose: validates SH `mov.b/w/l` with disp12 addressing in both load and store directions. Important symbols are `_lsrc/_wsrc/_bsrc` and corresponding destination storage, plus the repeated construction of `base-444` to exercise `@(444,r1)`. Risk: only positive displacement and one value pattern per width are checked.

## `sources/binutils-gdb/sim/testsuite/sh/movi.s`
Purpose: tests immediate move encodings `mov`, `movi20`, and `movi20s`. Important assertions prove sign extension and the shifted form for `movi20s`. Study note: this is a compact decode/constant-materialization reference for SH immediate forms.

## `sources/binutils-gdb/sim/testsuite/sh/movli.s`
Purpose: checks linked/conditional memory operations `movli.l` and `movco.l`. Important symbols are source/target pointers `xptr`, `yptr`, `zptr`, with the second `movco.l` intentionally unlinked and expected to leave `z` unchanged. Integration role is simulator atomic/linked-state coverage.

## `sources/binutils-gdb/sim/testsuite/sh/movua.s`
Purpose: exercises unaligned 32-bit loads `movua.l` in normal and post-increment forms across many byte offsets. Important configuration is compile-time endianness branching with `#ifdef LITTLE`, and pointer assertions after `@r1+`. Risk/study: this is one of the best visible specs here for unaligned load byte assembly; failures may be endianness-specific.

## `sources/binutils-gdb/sim/testsuite/sh/movxy.s`
Purpose: very broad SH-DSP test for `movx`/`movy` word/long transfers, addressing variants, paired issue (`movx || movy`), and alternate source/destination register classes (`x`, `y`, `a`, `m`). Important symbols are the initial simple functional checks, then the huge opcode-coverage blocks annotated with expected `.word` encodings. Risk: this file is more of an instruction-space conformance suite than a readable semantic test, so debugging requires mapping exact form families.

## `sources/binutils-gdb/sim/testsuite/sh/mulr.s`
Purpose: tests `mulr` with positive, negative, large, and overflowing operands. Important cases include `46340*46340` and `0x7ffff*0x7ffff`, with explicit result expectations in `r1`. Integration role is integer multiply correctness across sign and overflow behavior.

## `sources/binutils-gdb/sim/testsuite/sh/pabs.s`
Purpose: validates DSP packed absolute-value `pabs` on `x/y/a/m` register classes and under delayed-condition execution (`dct`/`dcf`). Important setup uses the harness’s `0xa5a5a5a5` pattern, whose absolute value becomes `0x5a5a5a5b`. Study note: this file also documents conditional-execution gating semantics for DSP ops.

## `sources/binutils-gdb/sim/testsuite/sh/padd.s`
Purpose: tests DSP packed add `padd`, conditional execution, and dual-issue interaction with `pmuls`. Important symbols are the simple `2+2=4` setup and combined `padd ... pmuls ...` issue slot test. Risk: packed-lane interpretation is mostly implicit; exact semantics come from expected scalarized results.

## `sources/binutils-gdb/sim/testsuite/sh/paddc.s`
Purpose: covers packed add-with-carry `paddc` with and without DSP carry condition set. Important configuration is `set_dcfalse` versus `set_dctrue`, producing `4` then `5` from the same operands. Integration role is small but important carry-state coverage for DSP arithmetic.

## `sources/binutils-gdb/sim/testsuite/sh/pand.s`
Purpose: validates DSP packed bitwise AND and its conditional forms. Important tests include `0xa5a5a5a5 & 0x5a5a5a5a == 0` and preservation of unrelated DSP registers. Study note: useful contrast with scalar SH `and.s`.

## `sources/binutils-gdb/sim/testsuite/sh/pass.s`
Purpose: minimal SH harness sanity test. It only sets/checks the canonical register pattern and then calls `pass`. Integration role is verifying the common startup/output macros.

## `sources/binutils-gdb/sim/testsuite/sh/pclr.s`
Purpose: checks DSP `pclr` clearing operations plus a paired `pmuls` issue case. Important symbols are direct register zeroing assertions and conditional execution via `dct`/`dcf`. Risk: data-path coverage is narrow, but control-gating coverage is good.

## `sources/binutils-gdb/sim/testsuite/sh/pdec.s`
Purpose: tests DSP packed decrement on `x` and `y` destinations and under `dct`/`dcf`. Important expected result is `0xa5a40000`, showing decrement of the high halfword-style packed field. Study note: compare with `pinc.s` for the opposite operation.

## `sources/binutils-gdb/sim/testsuite/sh/pdmsb.s`
Purpose: exhaustively probes DSP `pdmsb` result encoding for many bit patterns, both growing-from-zero and shrinking-from-all-ones forms. Important symbols are the long labeled progression `L0`..`L64` and expected `n << 16` results in `x1`. Risks: two edge assertions are commented out (`0` and `0xffffffff` cases), signaling ambiguity or incomplete understanding of exact edge semantics.

## `sources/binutils-gdb/sim/testsuite/sh/pinc.s`
Purpose: packed increment counterpart to `pdec.s`, again including conditional execution checks. Important expected value is `0xa5a60000`. Integration role is straightforward arithmetic-state coverage for DSP packed increment.

## `sources/binutils-gdb/sim/testsuite/sh/pmuls.s`
Purpose: tests DSP packed multiply-signed `pmuls`. Important note is in the comment: `2 x 2 = 8 (?)`, explicitly documenting surprising architecture semantics used by the test, with operands shifted into the packed format by `shll16`. Risk: this is semantically non-obvious, so simulator changes should be checked against architecture docs before treating failures as test bugs.

## `sources/binutils-gdb/sim/testsuite/sh/prnd.s`
Purpose: validates DSP packed rounding `prnd` on several fixed-point-like values and under conditional execution. Important cases are `0xa5a5a5a5 -> 0xa5a60000`, `1 -> 1`, `1.4999999 -> 1`, and `1.5 -> 2`, making the rounding rule visible. Integration role is fixed-point DSP rounding coverage.

## `sources/binutils-gdb/sim/testsuite/sh/pshai.s`
Purpose: exhaustive immediate arithmetic shift test `psha #imm, a0` for positive and negative shift counts. Important symbols are the monotonic left shifts from `1` up to bit 31, then reverse shifts back, with comments noting uncertainty around shift-by-32 behavior. Risk: edge semantics for count `32` are explicitly unclear even in the test.

## `sources/binutils-gdb/sim/testsuite/sh/pshar.s`
Purpose: register-count version of DSP arithmetic shift `psha x0, y0, x0`, using packed count values in `y0` and negation to test reverse shifts. Important structure mirrors `pshai.s` but also exercises `pneg` and register-sourced shift decoding. Risk: same ambiguity around very large counts remains.

## `sources/binutils-gdb/sim/testsuite/sh/pshli.s`
Purpose: immediate logical shift test `pshl #imm, a0`. Important coverage shows zero-fill behavior from `0x10000` up through overflow to zero at shift `16`, then reverse shifts back. Study note: compare with `pshai.s` to separate arithmetic and logical right-shift semantics.

## `sources/binutils-gdb/sim/testsuite/sh/pshlr.s`
Purpose: register-count logical shift counterpart to `pshli.s`. Important symbols are count values encoded in `y0` high-halfword positions and reverse testing through `pneg`. Integration role is register-source decode and zero-fill correctness for DSP logical shifts.

## `sources/binutils-gdb/sim/testsuite/sh/psub.s`
Purpose: tests DSP packed subtraction, conditional execution, and pairing with `pmuls`. Important cases are identical operands yielding zero, `100-25=75`, and `25-100=-75`, with combined issue proving `psub` and `pmuls` can coexist. Risk: packed-lane details are abstracted away into scalar-looking results.

## `sources/binutils-gdb/sim/testsuite/sh/pswap.s`
Purpose: validates DSP packed word-half swap across `x`, `y`, `a`, and `m` sourced values, plus `dct`/`dcf` gating. Important expected result is `0x7777a5a5` from `0xa5a57777`. Integration role is data-rearrangement semantics and conditional execution coverage.

## `sources/binutils-gdb/sim/testsuite/sh/pushpop.s`
Purpose: tests multi-register push/pop style instructions `movml.l` and `movmu.l`, including stack layout and PR inclusion. Important symbols are `_stack` from the harness, many `assertmem` checks on descending stack addresses, and restoration checks after `@r15+`. Risk: it assumes a precise memory frame layout, so ABI/harness mismatches will break it loudly.

## `sources/binutils-gdb/sim/testsuite/sh/resbank.s`
Purpose: covers banked register save/restore instructions `stbank`, `ldbank`, and `resbank`. Important symbols are macro `SEND` for bank/register addressing, magic `trapa #13` to set `ibnr`, and the second `resbank` test that restores from a synthetic stack frame with BO set. Integration role is deep simulator state management coverage; risk is heavy dependence on undocumented or harness-specific trap behavior.

## `sources/binutils-gdb/sim/testsuite/sh/sett.s`
Purpose: checks `sett`, `clrt`, and `movt`. Important structure is simple: manipulate the T bit, branch on it, then materialize it into `r1`. Study note: this is the baseline condition-code sanity test many other SH tests implicitly rely on.

## `sources/binutils-gdb/sim/testsuite/sh/shll.s`
Purpose: exhaustive scalar left-shift-by-one test for `shll`, including overflow to zero and T-bit-independent repeated operation. Important symbols are the long doubling chain and a shorter “another” confirmation sequence. Integration role is simple but exact shift semantics coverage.

## `sources/binutils-gdb/sim/testsuite/sh/shll16.s`
Purpose: tests `shll16` and cross-checks it against sixteen `shll` operations. Important symbols are the comparison between `r1` and `r7` after the manual loop. Study note: this validates both the macro-shift instruction and equivalence to repeated single shifts.

## `sources/binutils-gdb/sim/testsuite/sh/shll2.s`
Purpose: tests `shll2` repeated application. Important expected values confirm multiplication by four each time until zeroing. Integration role is compact coverage of fixed-count shift shortcuts.

## `sources/binutils-gdb/sim/testsuite/sh/shll8.s`
Purpose: tests `shll8` and cross-checks it against eight single-bit shifts. Important values are `0x100`, `0x10000`, `0x1000000`, then zero. Risk is minimal; this is a pure decode/execute shortcut equivalence test.

## `sources/binutils-gdb/sim/testsuite/sh/shlr.s`
Purpose: tests logical right shift `shlr`, including shifting bits into the T flag. Important symbols are the transition from `192` down to `0`, plus branch checks after shifting out `1` bits. Integration role is one of the few visible scalar tests that directly validates T-bit update on shifts.

## `sources/binutils-gdb/sim/testsuite/sh/shlr16.s`
Purpose: tests `shlr16` on the canonical `0xa5a5a5a5` pattern. Important expected results are `0xa5a5` then `0`. Study note: useful paired with `shll16.s` for fixed-count shift behavior.

## `sources/binutils-gdb/sim/testsuite/sh/shlr2.s`
Purpose: repeated logical right shift by two on the canonical pattern. Important expectations walk the exact hexadecimal decay sequence down to zero. Integration role is fixed-count shortcut validation.

## `sources/binutils-gdb/sim/testsuite/sh/shlr8.s`
Purpose: repeated logical right shift by eight. Important checkpoints are byte-wise collapse `0xa5a5a5 -> 0xa5a5 -> 0xa5 -> 0`. Risk is low; it is a direct byte-shift semantic test.

## `sources/binutils-gdb/sim/testsuite/sh/swap.s`
Purpose: tests `swap.b` and `swap.w` byte/word rearrangement. Important setup manually constructs source values in `r0` before asserting swapped results in `r1`. Integration role is register data-lane manipulation coverage.

## `sources/binutils-gdb/sim/testsuite/sh/testutils.inc`
Purpose: the central SH/SH-DSP test harness and assertion library. Important symbols include startup/exit/pass/fail paths, stack allocation, register/FPR setup and verification helpers, control/system register assertions, precision-mode toggles, DSP condition helpers, and memory assertions; nearly every SH test in this manifest depends on it for both ABI bootstrapping and correctness checks. Risks/study: it encodes many architectural assumptions in macros, so understanding these helpers is prerequisite to interpreting any SH test failure.

## `sources/binutils-gdb/sim/testsuite/v850/testutils.inc`
Purpose: V850 test harness with a small syscall ABI over `trap 31`. Important symbols are `_start`, `seti`, `_pass/_fail/_exit`, extensive branch-on-flag pass/fail macros, register equality helpers, and PSW flag inspection/reset helpers. Integration role is low-level scaffold for V850 simulator tests; the design makes tiny assembly tests concise and declarative.

## `sources/binutils-gdb/sim/v850/interp.c`
Purpose: core V850 simulator front-end and interrupt/memory configuration logic. Important symbols are `do_interrupt` (reset/NMI/maskable interrupt delivery with PSW/ECR/PC bookkeeping and `sim_engine_restart`), `sim_open` (allocates state, installs interrupt hooks, defines memory regions, configures machine-specific PSW masks, and wires register/PC accessors), `sim_create_inferior`, and `v850_reg_fetch/store`; dependencies include `sim-main.h`, `sim-options.h`, `v850-sim.h`, generated `itable.h`, BFD, and newlib syscall mapping. Risks/study: interrupt type is inferred by pointer subtraction against `interrupt_names`, register fetch/store ignore `length`, global `State` reset in `sim_create_inferior` suggests single-state assumptions, and only CPU 0 is actively handled here.

## `sources/binutils-gdb/sim/v850/local.mk`
Purpose: build recipe for the V850 simulator. Important configuration is `AM_CPPFLAGS_%C%` forcing 32-bit target word properties, the static library/program composition, and the `igen` pipeline that generates `icache`, `idecode`, `semantics`, `model`, `support`, `itable`, `engine`, and `irun` sources from `v850.igen`/`v850.dc` using `-G gen-direct-access` and `-G gen-zero-r0`. Integration role is essential binary-tooling/build glue; risk is typical generated-source fragility and dependency on `stamp-igen` freshness.

## `sources/binutils-gdb/sim/v850/sim-main.h`
Purpose: thin V850 simulator umbrella header. Important content is conditional inclusion of `sim-signal.h` and `v850-sim.h` depending on generated compilation-unit macros like `SEMANTICS_C`, `SUPPORT_C`, `ENGINE_C`, and `IDECODE_C`, plus the TODO about moving includes into igen outputs. Study note: this file exists mainly to keep generated and hand-written simulator code compiling with the right shared type definitions.
