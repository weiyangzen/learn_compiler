## `sources/binutils-gdb/sim/testsuite/aarch64/ldnr.s`
Purpose: AArch64 simulator test for `ld1r`/`ld2r`/`ld3r`/`ld4r` load-and-replicate structure instructions across no-offset, post-index immediate, and post-index register addressing. Key items: `input`, `input2`, vector registers `v0`-`v9`, reductions via `addv`/`addp`, and scalar compares against expected sums; dependency is `.include "testutils.inc"` for `start/pass/fail`. Integration role: ISA correctness coverage for AdvSIMD structured loads and writeback. Risks/study notes: checks rely on reduction identities rather than raw lane dumps, so debugging failures means tracing both load layout and later reductions; there is an unused `addv b9, v9.8b` result path, but it is never compared.

## `sources/binutils-gdb/sim/testsuite/aarch64/mla.s`
Purpose: Verifies non-widening vector multiply-accumulate `mla` for `.8b/.16b/.4h/.8h/.2s/.4s`. Key items: `input` loaded into `q0`, expected-result tables `m8b`..`m4s`, `movi v1,#1` seed, and compares of `v1.d[]` against memory constants; depends on `testutils.inc`. Integration role: checks arithmetic semantics and lane widths for AdvSIMD multiply-add. Risks/study notes: expected tables are precomputed golden values, so any failure could come from multiply, accumulation, lane width, or endianness assumptions.

## `sources/binutils-gdb/sim/testsuite/aarch64/mls.s`
Purpose: Companion test for vector multiply-subtract `mls` over the same element widths as `mla.s`. Key items: `m8b`..`m4s` golden data, `movi v1,#1`, `mls v1,...`, and scalarized compares from `v1.d[]`; depends on `testutils.inc`. Integration role: validates subtractive arithmetic path in AdvSIMD execution. Risks/study notes: like `mla.s`, failures are only localized by width block, not by individual lane.

## `sources/binutils-gdb/sim/testsuite/aarch64/mul.s`
Purpose: Tests non-widening vector `mul` for byte/halfword/word lane widths. Key items: golden tables `m8b`..`m4s`, `q0` load from `input`, and direct compares from result `v1` halves; dependency is `testutils.inc`. Integration role: basic arithmetic regression for AdvSIMD multiplication. Risks/study notes: address setup appears inconsistent: `adrp x3, ...` is issued, but loads use `[x0, #:lo12:m8b]` and similar rather than `[x3,...]`; if intentional, it assumes all labels share the same page as `input`, making this test more relocation/page-layout sensitive than the others.

## `sources/binutils-gdb/sim/testsuite/aarch64/pass.s`
Purpose: Smoke test that the AArch64 simulator can enter `_start` and terminate cleanly. Key items: only `start` and `pass` macros from `testutils.inc`. Integration role: minimal bring-up/sanity case. Risks/study notes: no ISA coverage beyond harness viability.

## `sources/binutils-gdb/sim/testsuite/aarch64/stn_multiple.s`
Purpose: Exercises AdvSIMD multiple-structure stores `st1`/`st2`/`st3`/`st4` with several element arrangements and writeback modes. Key items: `input`, zeroed `output`, vector loads into `q0`-`q3`, store sequences, reloads into `q4`-`q7`, reductions with `addv`, and compare-based validation; depends on `testutils.inc`. Integration role: covers store interleaving, addressing, and memory writeback semantics. Risks/study notes: validation uses reduced sums and selected lanes rather than byte-for-byte buffers, so some permutation bugs could escape if they preserve the tested aggregates.

## `sources/binutils-gdb/sim/testsuite/aarch64/stn_single.s`
Purpose: Tests single-lane structured stores `st1`/`st2`/`st3`/`st4` with different lane sizes and post-index forms. Key items: two 128-bit input blocks loaded into `q0`-`q3`, stores from specific lane indices like `{v0.b}[0]` and `{v0.s,v1.s,v2.s}[3]`, then reload and `addv`/compare checks; dependency is `testutils.inc`. Integration role: verifies lane extraction and memory layout for scalar-lane store instructions. Risks/study notes: as in `stn_multiple.s`, aggregate-based checks compress information, so study lane ordering carefully when debugging.

## `sources/binutils-gdb/sim/testsuite/aarch64/sumov.s`
Purpose: Verifies `smov` and `umov` transfers from SIMD lanes into general registers with sign and zero extension. Key items: mixed positive/negative byte/halfword/word data in `input`, lane moves into `w`/`x` registers, explicit constant synthesis via `movk`, and comparisons; depends on `testutils.inc`. Integration role: covers ABI-relevant scalar extraction semantics from AdvSIMD. Risks/study notes: good reference for lane indexing and extension behavior; failures here likely isolate extraction rather than vector arithmetic.

## `sources/binutils-gdb/sim/testsuite/aarch64/sumulh.s`
Purpose: Checks high-half 64x64 multiply instructions `smulh` and `umulh` on signed and unsigned corner cases. Key items: test cases `-2*2`, `(-1<<32)^2`, `-2*-2`, and `2*2`; constants are built with shifts and `movk`; dependency is `testutils.inc`. Integration role: validates high-product path and signedness handling in scalar integer execution. Risks/study notes: this is compact but high-value for corner-case arithmetic and sign interpretation.

## `sources/binutils-gdb/sim/testsuite/aarch64/tbnz.s`
Purpose: Verifies `tbnz`/`tbz` branch behavior at bit positions 0, 31, 32, and 63. Key items: carefully chosen masks and branch labels `.L1`-`.L8`, with immediate `fail` fallthroughs if the branch direction is wrong; depends on `testutils.inc`. Integration role: branch-decoder and bit-test coverage, especially around 32/64-bit edges. Risks/study notes: strong edge-condition test; any failure usually narrows directly to bit-index handling or inverted branch condition.

## `sources/binutils-gdb/sim/testsuite/aarch64/testutils.inc`
Purpose: Defines the AArch64 test harness macros used by the assembly tests. Key items: `exit`, `swiwrite`, `pass`, `fail`, and `start`; the macros synthesize service requests and invoke `hlt #0xf000`, and `start` emits `_start` plus `"pass\n"`/`"fail\n"` data. Integration role: common ABI between tests and the simulator’s semihosting/trap interface. Risks/study notes: this file is simulator-contract critical; changes here affect every AArch64 test’s control flow and output convention.

## `sources/binutils-gdb/sim/testsuite/aarch64/uzp.s`
Purpose: Tests `uzp1` and `uzp2` unzip operations across byte, halfword, word, and doubleword vector shapes. Key items: `input1`, `input2`, golden tables `zl*` and `zu*`, and compare logic using `v2.d[]`; depends on `testutils.inc`. Integration role: validates shuffle/permutation semantics in AdvSIMD. Risks/study notes: this file is a useful lane-layout reference because expected outputs are materialized explicitly.

## `sources/binutils-gdb/sim/testsuite/aarch64/xtl.s`
Purpose: Exercises extending-long instructions `uxtl`/`uxtl2` and `sxtl`/`sxtl2`. Key items: `input` with positive and negative byte/halfword/word patterns, accumulation via `addv`, and scalar compares; depends on `testutils.inc`. Integration role: checks zero/sign extension from lower and upper halves of vectors. Risks/study notes: one `sxtl v1.4s` block appears to build `x4` but never compares it, so that subcase may be incomplete in the visible source.

## `sources/binutils-gdb/sim/testsuite/aarch64/xtn.s`
Purpose: Tests narrowing extraction `xtn` and `xtn2` from larger element sizes into packed narrower vectors. Key items: `input`/`input2`, golden outputs `x16b`, `x8h`, `x4s`, and compares via `v2.d[]`; dependency is `testutils.inc`. Integration role: validates truncation and lower/upper-half packing behavior in AdvSIMD. Risks/study notes: expected vectors are explicit, making this a good study file for narrowing data layout.

## `sources/binutils-gdb/sim/testsuite/arm/iwmmxt/testutils.inc`
Purpose: ARM/iWMMXt test harness macros for simulator tests using Angel monitor SWIs. Key items: literal-loading helpers `mvi_h_gr`/`mvaddr_h_gr`, `start`, `pass`, `fail`, `exit`, and CPSR condition helpers `mvi_h_cnvz`/`test_h_cnvz`. Integration role: shared execution and assertion substrate for ARM-family tests in this subtree. Risks/study notes: comments note condition-code clobbering and portability concerns; many macros assume specific pass/fail string sizes and monitor behavior.

## `sources/binutils-gdb/sim/testsuite/arm/testutils.inc`
Purpose: Same general ARM test harness as the iWMMXt variant. Key items: startup labels, Angel ROM monitor SWIs, `test_h_gr`, and CPSR flag helper macros. Integration role: baseline support layer for ARM simulator assembly tests. Risks/study notes: macro side effects on condition codes are explicitly called out; consumers must treat `r0`-`r3` as clobbered.

## `sources/binutils-gdb/sim/testsuite/arm/thumb/testutils.inc`
Purpose: Thumb-specific test harness, marked `FIXME` and “wip”. Key items: `a_mvi_h_gr`, `start/pass/fail/exit`, and placeholder-looking flag macros `mvi_h_cc`/`test_h_cc` using `.if xxx`; depends on SWI-based monitor exits. Integration role: intended support layer for Thumb tests. Risks/study notes: visible bugs/incompleteness include `mvaddr_h_gr` storing `\val` instead of `\addr` and dummy `.if xxx` branches, so this file is not a trustworthy reference without broader context.

## `sources/binutils-gdb/sim/testsuite/arm/xscale/testutils.inc`
Purpose: XScale-flavored ARM test harness, effectively the same pattern as `arm/testutils.inc`. Key items: literal loaders, `start/pass/fail/exit`, register compare helper, and CPSR flag helpers. Integration role: common harness for XScale simulator tests. Risks/study notes: same monitor and flag-clobber caveats as the generic ARM version.

## `sources/binutils-gdb/sim/testsuite/avr/pass.s`
Purpose: Minimal AVR smoke test that just enters `start` and calls `pass`. Key items: depends on AVR `testutils.inc`. Integration role: simulator liveness check. Risks/study notes: no instruction coverage beyond harness startup/termination.

## `sources/binutils-gdb/sim/testsuite/avr/testutils.inc`
Purpose: AVR test harness macros using memory-mapped I/O-style `out` to emit characters and exit status. Key items: `outc`, `exit`, `pass`, `fail`, and `start`; `_start` is the only required entry symbol. Integration role: shared runtime contract for AVR assembly tests. Risks/study notes: hard-coded ports `0x32` and `0x2f` are simulator-specific ABI.

## `sources/binutils-gdb/sim/testsuite/bfin/10272_small.s`
Purpose: Regression for Blackfin small-memory/store behavior around `DEPOSIT` and word stores. Key items: `loadsym`, word stores at `tmp0+0x6`, `DEPOSIT(R1,R0)`, and `DBGA` assertions on resulting memory contents; depends on external `testutils.inc` macros not shown here. Integration role: captures an ordering-sensitive bug; comment explicitly says one instruction order previously failed. Risks/study notes: this is a narrow reproducer, valuable for scheduler/writeback regressions.

## `sources/binutils-gdb/sim/testsuite/bfin/10436.s`
Purpose: Tests DAG pointer update semantics with circular-buffer registers `I0/B0/L0/M0`. Key items: `l0=r3`, `[i0++]`, `[i0--]`, and equality checks that `I0` returns to its base when `L0` is active; depends on `testutils.inc`. Integration role: validates address-generation unit behavior and wrap rules. Risks/study notes: good focused reference for `L0` enabling/disabling effects.

## `sources/binutils-gdb/sim/testsuite/bfin/10622.s`
Purpose: Regression for combined multiply-accumulate and DAG register update in a dual-issue form. Key items: `r1.l = (a0 += r4.l *r4.l) (IS) || I2 += m2 || nop`, then `r0 = i2` with `dbga` checks on both halves. Integration role: exercises parallel execution and pointer post-update visibility. Risks/study notes: narrow but useful for pipe interaction bugs.

## `sources/binutils-gdb/sim/testsuite/bfin/10742.s`
Purpose: Checks partial write semantics when moving through pointer register `p5` and then overwriting only `p5.l`. Key items: `r5` initialization, `p5 = r5`, `p5.l = 0x1000`, and readback through `r0`; depends on `testutils.inc`. Integration role: validates pointer-register high/low half preservation. Risks/study notes: direct register-transfer sanity test.

## `sources/binutils-gdb/sim/testsuite/bfin/10799.s`
Purpose: End-to-end function-call test implementing a small dot product in `_dot`. Key items: stack frame setup, `CALL _dot`, loop via `LSETUP`, pointer walking with `P0`/`I0`, and expected sum `30`; dependencies are `testutils.inc` and the embedded `_a`/`_b` data arrays. Integration role: covers calling convention, loop hardware, memory loads, and multiply-add sequencing. Risks/study notes: because it mixes many subsystems, failures need decomposing into call/loop/load/arithmetic stages.

## `sources/binutils-gdb/sim/testsuite/bfin/11080.s`
Purpose: Tests `DISALGNEXCPT` behavior for misaligned data access exceptions. Key items: misaligned `I1`, expected `EXCAUSE` value `0x24`, before/after reads of `SEQSTAT`, and branch logic that expects the exception cause not to equal `R7` after the guarded load. Integration role: exception and status-register coverage. Risks/study notes: branch sense is subtle; the comment says misaligned access should yield `0x24`, but the test jumps to `_fail` if `R6 == R7`, so study simulator semantics of `DISALGNEXCPT` carefully.

## `sources/binutils-gdb/sim/testsuite/bfin/7641.s`
Purpose: Tests `TESTSET` condition-code behavior and memory byte mutation. Key items: `element1`/`element2`, `TESTSET(P0)`/`TESTSET(P1)`, `CC` capture into registers, and readback showing MSB set for previously zero byte. Integration role: synchronization/atomic-instruction semantics coverage. Risks/study notes: expected `R3` value `0x0082` shows the instruction leaves existing low bits intact while setting the top bit.

## `sources/binutils-gdb/sim/testsuite/bfin/PN_generator.s`
Purpose: Implements and validates a pseudo-noise sequence generator using `BXORSHIFT` on accumulators. Key items: polynomial in `A1`, initial state in `A0`, nested `LSETUP` loops, output buffer, and eight golden 16-bit outputs. Integration role: exercises accumulator bitwise operations, loops, and memory stores in a realistic algorithmic pattern. Risks/study notes: dense but high-signal example of accumulator-centric programming.

## `sources/binutils-gdb/sim/testsuite/bfin/a0.s`
Purpose: Simple ALU sanity test for shifts and adds on `R0`. Key items: repeated `<<=` and `+=` with `DBGA` checks. Integration role: tiny arithmetic smoke test. Risks/study notes: good first file when validating harness/debug output.

## `sources/binutils-gdb/sim/testsuite/bfin/a0shift.S`
Purpose: Large Blackfin regression covering accumulator operations, dual-issue ALU/MAC/shift forms, and `ASTAT` flag behavior. Key items: many `CHECKREG` assertions, use of `test.h` symbolic flags like `_VS`, `_V`, `_AN`, and explicit reads of `A0/A1` parts. Integration role: deep semantic coverage for DSP arithmetic, saturation, accumulator state, and status flags. Risks/study notes: this is one of the densest files here; useful as a flag-behavior oracle but hard to debug without stepping instruction by instruction.

## `sources/binutils-gdb/sim/testsuite/bfin/a1.s`
Purpose: Checks immediate encoding bounds and halfword loads into data/pointer registers. Key items: `63`, `-64`, writes to `.L`/`.H` halves of `R0` and `P0`, and `DBGA` verification. Integration role: immediate-decoder and halfword-assignment sanity. Risks/study notes: compact reference for imm7 edge coverage.

## `sources/binutils-gdb/sim/testsuite/bfin/a10.s`
Purpose: ALU regression for dual 16-bit `MAX`, `MIN`, and `ABS`, including `ASTAT`/condition-bit effects. Key items: lane-pair inputs in `R0`/`R1`, many `CC = flag` probes, and `_DBG` points around ABS. Integration role: verifies packed 16-bit comparisons, saturation cases, and flag setting. Risks/study notes: broad but systematic; study alongside `a9.s` for 32-bit analogs.

## `sources/binutils-gdb/sim/testsuite/bfin/a11.S`
Purpose: Exhaustive rounding test for `RND`, `RND12`, and `RND20` modes plus flag outcomes. Key items: many commented arithmetic derivations, `CHECKREG` against `ASTAT` symbolic masks from `test.h`, and boundary cases at saturation/zero. Integration role: strong coverage for rounding hardware and status flags. Risks/study notes: comments encode the intended arithmetic model, making this a high-value specification surrogate.

## `sources/binutils-gdb/sim/testsuite/bfin/a12.s`
Purpose: Tests `saa` accumulation behavior. Key items: repeated `saa(r1:0,r3:2)` on different inputs and checks of `A0.w`/`A1.w`. Integration role: validates special DSP accumulation instruction semantics. Risks/study notes: because `saa` is less common, this file is useful as a compact behavioral reference.

## `sources/binutils-gdb/sim/testsuite/bfin/a2.s`
Purpose: Verifies 32-bit memory loads through `P0` and `FP` with positive and negative displacements over a large data table. Key items: `middle` label, dense sequence of `[P0+offset]` and `[FP+offset]` loads, and `DBGA` checks of low halves. Integration role: addressing-mode coverage for word loads. Risks/study notes: only low halves are checked, but source data increments linearly so address errors are still easy to spot.

## `sources/binutils-gdb/sim/testsuite/bfin/a20.S`
Purpose: Flag-focused regression for saturated arithmetic, `ABS`, and `PACK`. Key items: `CHECKREG` against `ASTAT` masks from `test.h`, packed-half operations like `+|+`, and corner cases around `0x8000`. Integration role: validates precise flag side effects, not just numeric results. Risks/study notes: especially useful when `ASTAT` semantics drift.

## `sources/binutils-gdb/sim/testsuite/bfin/a21.s`
Purpose: Tests accumulator add/subtract with and without saturation. Key items: explicit accumulator setup via `.w` and `.x`, paired `R3 = A1 + A0, R4 = A1 - A0 (S|NS)`, and `DBGA` checks. Integration role: accumulator arithmetic and saturation semantics coverage. Risks/study notes: straightforward result-focused test; status flags are not the main target here.

## `sources/binutils-gdb/sim/testsuite/bfin/a22.s`
Purpose: Verifies negation of accumulators and register negation. Key items: several `A0 = -A0`, paired `A1 = -A1, A0 = -A0`, and final `R3 = -R0 (V)`; uses `DBGA` and `_DBG`. Integration role: arithmetic sign inversion and special-case behavior for accumulator wide values. Risks/study notes: good complement to `a23.s` ABS coverage.

## `sources/binutils-gdb/sim/testsuite/bfin/a23.s`
Purpose: Tests accumulator absolute-value behavior for various positive and negative wide values, including dual-issue ABS of `A1` and `A0`. Key items: repeated `A0 = ABS A0`, `A1 = ABS A0`, and result checks of `.w`/`.x`. Integration role: accumulator magnitude semantics coverage. Risks/study notes: narrow numeric checks, not flag-heavy.

## `sources/binutils-gdb/sim/testsuite/bfin/a24.s`
Purpose: Sanity test for accumulator `.x` extraction into a data register. Key items: `A0.x = R0` then `R1 = A0.x` with expected low-byte result. Integration role: very small register-transfer regression. Risks/study notes: useful if accumulator-part moves break.

## `sources/binutils-gdb/sim/testsuite/bfin/a25.s`
Purpose: Tests writing accumulator word part from another accumulator’s `x` part. Key items: `A1.x = R4`, `A0.w = A1.x`, `_DBG A0`, and checks on `A0.w`/`A0.x`. Integration role: accumulator subfield move semantics. Risks/study notes: focused on part-selection correctness.

## `sources/binutils-gdb/sim/testsuite/bfin/a26.s`
Purpose: Exercises `SEARCH` with `(GT)` and `(LT)` modes and checks how outputs map into `(R1,R0)` and accumulators. Key items: `foo` scratch area, `(R1,R0)=SEARCH R2 (...)`, pointer/result comparisons, and `A0/A1` inspection. Integration role: special search instruction correctness. Risks/study notes: the test documents which output register carries the found pointer for each mode.

## `sources/binutils-gdb/sim/testsuite/bfin/a3.s`
Purpose: Verifies 16-bit loads with signed address displacements around `middle`, using both `P1` and `FP`. Key items: exhaustive `W [reg + offset] (Z)` sequence and `.dw` table from 0 to 99. Integration role: halfword addressing-mode coverage. Risks/study notes: excellent address-generation stress test; zero-extension is part of the contract being checked.

## `sources/binutils-gdb/sim/testsuite/bfin/a30.s`
Purpose: Tests complex add/subtract with saturation and arithmetic shift-right behavior on packed fractional values. Key items: fractional literals like `0.5`, `0.125`, `+|+`/`-|- (S, ASR)`, and `_DBGCMPLX` traces. Integration role: complex-number DSP arithmetic coverage. Risks/study notes: uses assembler fractional syntax, so it is also a parser/encoding test.

## `sources/binutils-gdb/sim/testsuite/bfin/a4.s`
Purpose: Branch-sign-bits regression using `JUMP.L`/`JUMP.S` across aligned labels. Key items: staged jumps `xx -> aa -> bb -> ccd`, trivial `red` subroutine, and final compare that `R0` equals `3`. Integration role: branch encoding/range correctness. Risks/study notes: alignment directives matter here; useful for relocation/sign-extension bugs.

## `sources/binutils-gdb/sim/testsuite/bfin/a5.s`
Purpose: Packed-halfword add/subtract test with saturation/no-saturation and flag checks. Key items: assignments to `.L`/`.H`, operations like `R3.L = R0.H + R1.L (S|NS)`, and many `CC` flag reads. Integration role: dual-16-bit ALU semantics plus `ASTAT` coverage. Risks/study notes: compact but systematic around positive/negative overflow.

## `sources/binutils-gdb/sim/testsuite/bfin/a6.s`
Purpose: Tests parallel halfword add `+|+` variants, including saturation, cross-over, and flag effects. Key items: `R7 = R0 +|+ R1`, `(S)`, `(CO)`, `(SCO)`, plus `CC` probes. Integration role: packed arithmetic and special cross-lane modes coverage. Risks/study notes: useful to distinguish plain, saturated, and cross-over execution paths.

## `sources/binutils-gdb/sim/testsuite/bfin/a7.s`
Purpose: Mixed regression for logic ops, compares, bit tests, shifts, and resulting condition bits. Key items: repeated reads of `AZ/AN/AV*`, then a larger block of integer ops whose final register values are checked. Integration role: combines flag-behavior smoke tests with ordinary ALU correctness. Risks/study notes: because several unrelated operations are chained, isolate failures by block.

## `sources/binutils-gdb/sim/testsuite/bfin/a8.s`
Purpose: Tests byte/halfword extraction and sign/zero extension forms like `R0.L (X)` and `R1.B`. Key items: assignments to data halves, conversion operations into `R4`-`R7`, and one visible result check. Integration role: operand-conversion sanity. Risks/study notes: this visible snippet only asserts part of the behavior; other computed values are not checked.

## `sources/binutils-gdb/sim/testsuite/bfin/a9.s`
Purpose: 32-bit `MAX`, `MIN`, and `ABS` regression with extensive condition-bit checks. Key items: signed boundary values, `CC` reads after each operation, and `_DBG` around ABS. Integration role: scalar compare/abs semantics and `ASTAT` behavior. Risks/study notes: companion to `a10.s`; compare them to distinguish 32-bit vs packed-16-bit rules.

## `sources/binutils-gdb/sim/testsuite/bfin/abs-2.S`
Purpose: Precise `ABS` instruction flag test on a negative non-overflow input. Key items: `test.h` symbolic masks, saved `ASTAT` before/after, and checks for cleared, set, and unaffected flags. Integration role: narrow status-register oracle for ABS. Risks/study notes: highly useful for flag regressions because it distinguishes unchanged bits from cleared/set bits.

## `sources/binutils-gdb/sim/testsuite/bfin/abs-3.S`
Purpose: ABS zero-case flag regression. Key items: input zero, expected result zero, and explicit checks that `AZ` is set while `AN/V/V_COPY` are clear and other bits are preserved. Integration role: corner-case flag semantics for ABS. Risks/study notes: minimal but exact.

## `sources/binutils-gdb/sim/testsuite/bfin/abs-4.S`
Purpose: ABS overflow-case test for `0x80000000`-style input. Key items: expected saturated result `0x7fffffff`, and required set bits `V|V_COPY|VS`; uses `test.h`. Integration role: one of the highest-value edge-case flag tests. Risks/study notes: distinguishes overflow from ordinary negation cleanly.

## `sources/binutils-gdb/sim/testsuite/bfin/abs.S`
Purpose: ABS positive-input baseline. Key items: result should be unchanged, cleared flags verified, unaffected bits preserved. Integration role: complements the negative/zero/overflow ABS regressions. Risks/study notes: useful control case when comparing with `abs-2/3/4`.

## `sources/binutils-gdb/sim/testsuite/bfin/abs_acc.s`
Purpose: Regression for accumulator ABS side effects on `AV0/AV1`, plus a note about `AN` behavior. Key items: repeated `A0=abs A0`, `A1=abs A1`, dual-issue ABS, and many explicit `cc = flag` reads. Integration role: status-flag validation for accumulator ABS, separate from scalar ABS tests. Risks/study notes: comments indicate known behavioral quirks (“ACP 5.7”, “ACP 5.8”), making this historically motivated.

## `sources/binutils-gdb/sim/testsuite/bfin/acc-rot.s`
Purpose: Exhaustive accumulator rotate (`ROT`) test suite with macro-generated cases for `A0` and `A1`, immediate and register-specified shifts, and carry behavior. Key items: macros `atest_setup`, `atest_check`, `_atest`, `atest`; checks of `.W`, `.X`, and `CC`. Integration role: deep coverage of 40-bit accumulator rotation semantics. Risks/study notes: this file is a strong executable spec for rotate behavior across many shift counts.

## `sources/binutils-gdb/sim/testsuite/bfin/acp5_19.s`
Purpose: Very small regression that `A0.x` reads back zero after clearing `A0`. Key items: `a0 = 0; r0 = a0.x; dbga ...`. Integration role: accumulator state reset sanity. Risks/study notes: tiny but targeted.

## `sources/binutils-gdb/sim/testsuite/bfin/acp5_4.s`
Purpose: Tests whether `RND` sets `AZ` correctly across zero/non-zero and overflow scenarios. Key items: several `R0 -> R1.L = R0 (RND)` cases and post-read of `AZ` through `CC`. Integration role: rounding flag regression. Risks/study notes: comments describe intended behavior; useful when `RND` result is right but flags are wrong.

## `sources/binutils-gdb/sim/testsuite/bfin/add_imm7.s`
Purpose: Checks flag behavior for adding imm7 negatives/edges. Key items: `r2 += -63`, `r2 += -64`, `astat` reads, and expected halfword values in `DBGA`. Integration role: immediate-add decoder and flag update coverage. Risks/study notes: concise edge-case file.

## `sources/binutils-gdb/sim/testsuite/bfin/add_shift.S`
Purpose: Regression for flags on `(dreg+dreg)<<1/<<2`. Key items: `CHECKREG` of `ASTAT` masks from `test.h`, plus a case where add overflows to zero before shift. Integration role: combined arithmetic/shift flag semantics. Risks/study notes: comments identify the exact ACP issue targeted.

## `sources/binutils-gdb/sim/testsuite/bfin/add_sub_acc.s`
Purpose: Tests accumulator add/subtract side effects on `ASTAT`, especially that some forms should not set flags. Key items: repeated `A0 -= A1` / `A0 += A1`, manual `astat` presets, and expected status reads via `dbga`. Integration role: regression around accumulator-status coupling. Risks/study notes: comment says “A0 -= A1 doesn't set flags”; this is the core behavior under test.

## `sources/binutils-gdb/sim/testsuite/bfin/addsub_flags.S`
Purpose: Checks which `ASTAT` bits are affected by dual ALU add/sub operations. Key items: `CHECKREG` against masks, scalar and accumulator variants of `r1=a0+a1, r3=a0-a1`, and saturated forms. Integration role: precise flag-side-effect documentation in executable form. Risks/study notes: valuable for differentiating affected bits (`AZ`, `AN`, `AC0`, `AC1`, `V`, `VS`) from unaffected `AV*`.

## `sources/binutils-gdb/sim/testsuite/bfin/algnbug1.s`
Purpose: Regression for aligned vs deliberately misaligned loads under `DISALGNEXCPT`. Key items: aligned `blocka`, then `I0 += M0` with `M0=1`, followed by guarded loads and expected halfword results. Integration role: misalignment handling and byte assembly on misaligned fetches. Risks/study notes: comments imply a historical bug; good focused reproducer.

## `sources/binutils-gdb/sim/testsuite/bfin/algnbug2.s`
Purpose: Extended misalignment regression repeating the `I0 += M0` pattern several times. Key items: multiple guarded loads from `blocka` with `M0=1`, repeated `DBGA` checks. Integration role: stability test for repeated misaligned access handling. Risks/study notes: the final block checks slightly fewer fields, so it may be targeting a specific trailing-state bug.

## `sources/binutils-gdb/sim/testsuite/bfin/argc.c`
Purpose: C-level simulator test for `argc`/`argv` handling with declared program options. Key items: header metadata `# cc: -msim` and `# progopts: a bb ccc dddd`, helper `streq`, and `main` returning error codes or printing `"pass"`. Integration role: validates simulator process startup ABI for hosted C programs, not just raw assembly. Risks/study notes: `puts` is used without a visible declaration in this snippet; build system likely supplies standard headers or tolerates implicit declaration depending on toolchain mode.

## `sources/binutils-gdb/sim/testsuite/bfin/ashift.s`
Purpose: Exhaustive arithmetic-shift test generator for 16-bit values across wide signed shift ranges, with and without saturation. Key items: `ashift_test` macro, inputs `0x8001`, `0x4002`, `0x0001`, shift counts from `33` to `-34`, and `(S)` variants. Integration role: strong specification of 16-bit shift-count interpretation and saturation rules. Risks/study notes: one of the best reference files in this set for shift semantics.

## `sources/binutils-gdb/sim/testsuite/bfin/ashift_flags.s`
Purpose: Tests `ASTAT` flag outcomes for scalar and accumulator `ASHIFT`. Key items: preloaded data block `data0`, scalar saturated shifts, accumulator `A0`/`A1 = ASHIFT ...`, and expected `V/VS/AN` or `AV*` behavior. Integration role: complements `ashift.s` by focusing on flags. Risks/study notes: `data0` is laid out as words but consumed as register loads, so endianness/layout matters.

## `sources/binutils-gdb/sim/testsuite/bfin/ashift_left.s`
Purpose: Minimal left arithmetic-shift smoke test. Key items: macro `test`, one case `2 >>> 1 (S)` expecting `1`, then `pass`. Integration role: probably a regression for a specific parser/encoding ambiguity. Risks/study notes: tiny scope; note that the comment says left ashift while the visible operator is `>>>`, so naming and notation are easy to misread.

## `sources/binutils-gdb/sim/testsuite/bfin/b0.S`
Purpose: Tests writing individual `ASTAT` bits via symbolic names like `AZ = CC`, `AN = CC`, `AC0 = CC`, `AV0 = CC`, `AQ = CC`. Key items: `CHECKREG` against `test.h` masks after each modification. Integration role: validates sysreg bit-move semantics. Risks/study notes: good reference for which writes preserve or clear unrelated bits.

## `sources/binutils-gdb/sim/testsuite/bfin/b1.s`
Purpose: Minimal conditional-branch sanity test using `IF CC JUMP`. Key items: `CC = R0 == R0`, branch to label `4`, then success/failure split. Integration role: branch condition smoke test. Risks/study notes: extremely narrow.

## `sources/binutils-gdb/sim/testsuite/bfin/b2.S`
Purpose: Tests `BITTST`, `BITSET`, and resulting `ASTAT`/`CC` behavior. Key items: transitions from zero to set bits in `R0`, `R5 = ASTAT`, and `CHECKREG` against masks. Integration role: bit-manipulation semantics plus flag state. Risks/study notes: concise reference for how bit ops interact with `AZ/AC0`.

## `sources/binutils-gdb/sim/testsuite/bfin/brcc.s`
Purpose: Large control-flow regression for branch-on-condition stalls and delayed effects. Key items: many labels (`pass_1`, `back`, `skip`, `pass_2`, etc.), pointer increments into `foo`, saved/restored `CC`, and address comparisons through `P1`. Integration role: branch pipeline, kill/stall, and PC update correctness. Risks/study notes: dense and stateful; debugging requires following pointer arithmetic as a proxy for executed-path verification.

## `sources/binutils-gdb/sim/testsuite/bfin/brevadd.s`
Purpose: Tests bit-reversed address update via `I2 += M2 (BREV)`. Key items: `L2=0`, `M2=-4`, `I2` initialized high, then compared to `0x10000002`. Integration role: DAG bit-reverse addressing coverage. Risks/study notes: narrow but important for DSP memory patterns.

## `sources/binutils-gdb/sim/testsuite/bfin/byteop16m.s`
Purpose: Exhaustive test table for `BYTEOP16M` with and without `(R)` rounding/rotation mode. Key items: macros `check_it` and `test_byteop16m`, source registers `R1:0` and `R3:2`, and many expected result pairs keyed by `I0/I1` selectors. Integration role: executable spec for this byte-operation instruction’s lane-selection matrix. Risks/study notes: very valuable lookup-style reference; failures localize cleanly by selector pair.

## `sources/binutils-gdb/sim/testsuite/bfin/byteop16p.s`
Purpose: Similar exhaustive matrix for `BYTEOP16P` and its `(R)` form. Key items: `test_byteop16p` macro and expected result tables over all selector combinations. Integration role: validates packed byte operation semantics for another opcode family. Risks/study notes: compare alongside `byteop16m.s` to understand opcode-family differences.

## `sources/binutils-gdb/sim/testsuite/bfin/byteop1p.s`
Purpose: Table-driven regression for `BYTEOP1P` with plain, `(T)`, `(R)`, and `(T,R)` modes. Key items: `test_byteop1p` macro and comprehensive expected constants. Integration role: covers multiple modifier combinations of the same instruction family. Risks/study notes: good for decode/modifier bugs because mode coverage is explicit.

## `sources/binutils-gdb/sim/testsuite/bfin/byteop2p.s`
Purpose: Tests `BYTEOP2P` mode variants `rndl`, `rndh`, `tl`, `th` and each with `(r)`. Key items: `test_byteop2p` macro and expected result table. Integration role: modifier-decoder and packed-byte arithmetic coverage. Risks/study notes: compact but broad matrix; use it as an oracle for modifier semantics.

## `sources/binutils-gdb/sim/testsuite/bfin/byteop3p.s`
Purpose: Exhaustive `BYTEOP3P` test across selectors and `(LO|HI)` plus optional `(R)` modifiers. Key items: `test_byteop3p` macro, several different source data regimes, and all selector combinations. Integration role: packed-byte/shuffle instruction coverage. Risks/study notes: especially useful because later blocks include nontrivial source patterns, not just all-ones/all-zeros.

## `sources/binutils-gdb/sim/testsuite/bfin/byteunpack.s`
Purpose: Tests `BYTEUNPACK` and `BYTEUNPACK (R)` with documented PRM examples. Key items: macros `bu_test`/`bu_r_test`, source constants `BEEFBADD` and `FEEDFACE`, and selector via `I0`. Integration role: validates unpacking order against handbook-style examples. Risks/study notes: strong study file because comments say values are taken from the PRM.

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_arith_r_sft.s`
Purpose: Generated-style regression for arithmetic right shifts with variable counts including negative/edge counts. Key items: many `imm32` setup blocks, `Rn >>>= Rm`, and `CHECKREG` outputs. Integration role: wide combinational coverage of scalar arithmetic shift behavior. Risks/study notes: naming and the large input matrix suggest auto-generated origin; useful for breadth, less so for conceptual clarity.

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_conv_b.s`
Purpose: Generated conversion test for zero-extending `.B` byte extracts across many source registers. Key items: repeated `Rn = Rm.B (Z)` patterns and `CHECKREG` outputs. Integration role: converter instruction and operand-read coverage. Risks/study notes: matrix-style; easiest to read as systematic register-source permutations.

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_conv_h.s`
Purpose: Generated conversion test for zero-extending `.L` halfword extracts. Key items: `Rn = Rm.L (Z)` across many register combinations with fixed expected outputs. Integration role: halfword conversion semantics coverage. Risks/study notes: complements `conv_b`/`conv_xh`.

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_conv_mix.s`
Purpose: Mixed conversion/negation/toggle regression combining `.B (X)`, `.L (X|Z)`, unary `-`, and `~`. Key items: chains of dependent assignments and `CHECKREG` states after each block. Integration role: checks interaction between conversion opcodes and ordinary unary ops. Risks/study notes: harder to localize than single-op tests because later values depend on earlier conversions.

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_conv_neg.s`
Purpose: Generated regression for unary negation `- Rm` across register permutations. Key items: each block negates one register and copies that result through several destinations. Integration role: scalar two’s-complement negation semantics and register dependency coverage. Risks/study notes: useful mainly as breadth testing.

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_conv_toggle.s`
Purpose: Generated regression for bitwise complement `~ Rm`. Key items: same permutation style as `conv_neg.s`, with expected toggled values. Integration role: unary bitwise-not correctness across many read/write register combinations. Risks/study notes: good decode/regfile stress, limited conceptual complexity.

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_conv_xb.s`
Purpose: Generated test for sign-extending byte extraction `.B (X)`. Key items: register-permutation blocks and `CHECKREG` of sign-extended 32-bit results. Integration role: sign-extension behavior coverage. Risks/study notes: compare with `conv_b.s` to isolate zero-vs-sign extension.

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_conv_xh.s`
Purpose: Generated test for sign-extending halfword extraction `.L (X)`. Key items: repeated `Rn = Rm.L (X)` blocks and expected sign-preserved values. Integration role: sign-extension coverage for halfword conversion. Risks/study notes: pairs naturally with `conv_h.s`.

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_divq.s`
Purpose: Generated-style regression for `DIVQ` across many operand/count patterns. Key items: `DIVQ (Rn,Rm)` sequences after loading different low halves like `1`, `-1`, `31`, `-31`, `15`, `-15`, `24`, `-24`; checks all destination registers. Integration role: division-step instruction semantics and quotient/remainder state evolution. Risks/study notes: the instruction is iterative and non-obvious; this file is mostly useful as a golden-output corpus.

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_divs.s`
Purpose: Parallel regression for `DIVS`, structured like `divq.s`. Key items: same count cases and extensive `CHECKREG` outputs. Integration role: signed division-step semantics coverage. Risks/study notes: useful to compare directly with `divq.s` to understand opcode differences.

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_log_l_sft.s`
Purpose: Generated regression for logical left shift `<<=` with many counts, including edge cases. Key items: per-block register initialization and `CHECKREG` outputs after variable-count shifts. Integration role: scalar logical left shift correctness and count interpretation coverage. Risks/study notes: breadth-first rather than explanatory.

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_log_r_sft.s`
Purpose: Generated regression for logical right shift `>>=` with variable counts and edge counts. Key items: many initialized register blocks and expected outputs. Integration role: scalar logical right shift semantics coverage. Risks/study notes: compare with `arith_r_sft` to separate sign-propagating vs zero-filling behavior.

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_shadd_1.s`
Purpose: Generated regression for `(Ra + Rb) << 1` across many register pairings. Key items: repeated arithmetic patterns and destination checks. Integration role: combined add-and-shift data path coverage. Risks/study notes: mostly broad pipeline/decode testing.

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_shadd_2.s`
Purpose: Same pattern as `shadd_1.s` but with left shift by 2. Key items: `(Ra + Rb) << 2` blocks and expected outputs. Integration role: combined add/shift datapath coverage for a different immediate. Risks/study notes: compare with `shadd_1.s` for shift-stage issues.

## `sources/binutils-gdb/sim/testsuite/bfin/c_br_preg_killed_ac.s`
Purpose: Regression that predicted/conditional PC-relative jumps kill following instructions that would otherwise touch arithmetic/cache-relevant state. Key items: many `JUMP (PC + P4)` stages with “killed” comments on ALU, logic, load/store, and immediate instructions; final register invariants remain unchanged. Integration role: branch kill semantics for P-register-relative jumps. Risks/study notes: the comments are the core spec here; use them to see which following instruction should be annulled.

## `sources/binutils-gdb/sim/testsuite/bfin/c_br_preg_killed_ex1.s`
Purpose: Similar kill regression using `IF !CC JUMP` and explicit EX1 comments. Key items: sequential labels, each with a following instruction that should be killed, ending in unchanged register checks. Integration role: branch annulment across different execution slots. Risks/study notes: companion to `killed_ac.s`, but branch form differs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_br_preg_stall_ac.s`
Purpose: Branch-stall regression for PC-relative jumps where surrounding operations must not corrupt visible state. Key items: stack scratch on `SP`, saving/loading `P2` through memory, `JUMP (PC + P2)`, and invariant register checks. Integration role: stall timing correctness rather than kill correctness. Risks/study notes: the initial `SP += -12` comment matters; this test assumes writable stack.

## `sources/binutils-gdb/sim/testsuite/bfin/c_br_preg_stall_ex1.s`
Purpose: Similar stall regression using conditional branch plus EX1-side instructions. Key items: `IF !CC JUMP LABEL1`, then `JUMP (PC + P1)` and a killed `JUMP (PC + P2)` path. Integration role: verifies branch stall/annul behavior in a slightly different pipeline arrangement. Risks/study notes: useful paired with `stall_ac.s`.

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_bp1.s`
Purpose: Basic branch-prediction (`BP`) correctness test for `IF CC` and `IF !CC` cases. Key items: toggling `CC`, labels `good1/good2/good3`, and zeroed error registers. Integration role: minimal predicted-branch behavior smoke test. Risks/study notes: simple control-flow oracle.

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_bp2.s`
Purpose: Variant of `bp1` with `BP` also applied to the false branch after `good1`. Key items: same structure, slightly different modifier placement. Integration role: decode/modifier coverage for `BP` placement. Risks/study notes: compare directly with `bp1/bp3/bp4`.

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_bp3.s`
Purpose: Variant where both initial true and later false branches use `BP`. Key items: same zero-register invariant structure. Integration role: another permutation in branch-prediction modifier coverage. Risks/study notes: differences from neighboring files are small but intentional.

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_bp4.s`
Purpose: Variant with `BP` on all conditional branches in the pattern. Key items: same control skeleton as the other `bp*` files. Integration role: complete modifier-placement coverage for this micro-pattern. Risks/study notes: these four files act as a small matrix.

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_brf_bp.s`
Purpose: Tests branch-on-false with `BP`, including cases that should and should not branch after toggling `CC`. Key items: `IF !CC JUMP ... (BP)` chain and final invariant register checks. Integration role: predicted false-branch semantics coverage. Risks/study notes: mirror this with `brt` files.

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_brf_brt_bp.s`
Purpose: Mixed true/false predicted-branch regression using real comparison `CC = R4 < R5`. Key items: alternating `IF CC` and `IF !CC` branches with `BP`, ensuring only the intended path executes. Integration role: combined brf/brt predicted branch coverage. Risks/study notes: uses nontrivial `CC` source, unlike the toggle-only tests.

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_brf_brt_nbp.s`
Purpose: Non-`BP` version of mixed true/false conditional branches. Key items: same skeleton as the BP version but plain branches. Integration role: baseline behavior without prediction modifier. Risks/study notes: useful A/B comparison against `..._bp.s`.

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_brf_fbkwd.s`
Purpose: Tests forward and backward false branches with a backward jump to `JBACK`. Key items: initial `IF !CC JUMP SUBR`, then inside `SUBR` another `IF !CC JUMP JBACK`. Integration role: branch target direction and relocation coverage. Risks/study notes: compact but sensitive to label resolution.

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_brf_nbp.s`
Purpose: Non-predicted branch-on-false regression. Key items: `IF !CC JUMP` chain, deliberate bad labels, and invariant register checks. Integration role: baseline brf semantics. Risks/study notes: compare with `brf_bp.s` for prediction-only deltas.

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_brt_bp.s`
Purpose: Predicted branch-on-true regression. Key items: repeated `IF CC JUMP ... (BP)` cases after toggling `CC`. Integration role: minimal `brt` predicted-branch coverage. Risks/study notes: sibling of `brt_nbp.s`.

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_brt_nbp.s`
Purpose: Non-predicted branch-on-true baseline. Key items: same structure as `brt_bp.s` without `BP`. Integration role: baseline `IF CC JUMP` semantics. Risks/study notes: use for comparison when only `BP` behavior is suspect.

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_kills_dhits.s`
Purpose: Large regression that conditional branches kill many following instruction classes on a data-hit path. Key items: two phases of killed instructions, covering ALU, DSP MAC/ALU/shift, reg moves, sysreg moves, and DSP load/store; invariant checks before and after. Integration role: broad annulment semantics across multiple pipelines. Risks/study notes: this is a major umbrella regression; the killed-instruction comments are the primary specification.

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_kills_dmiss.s`
Purpose: Same conceptual regression as `kills_dhits.s`, but titled for data-cache miss conditions. Key items: nearly identical killed instruction coverage, with `DATA1` in a separate `.data` block. Integration role: ensures branch annul semantics do not differ across hit/miss conditions. Risks/study notes: compare with `kills_dhits.s`; visible source differences are small.

## `sources/binutils-gdb/sim/testsuite/bfin/c_cactrl_iflush_pr.s`
Purpose: Tests `IFLUSH [P1]` around a branch into `SUBR1`, while preserving preceding DSP computations. Key items: accumulators `A0/A1`, `IFLUSH`, later jump to `SUBR1`, and result checks on `R2`-`R5`; data blocks are present but unused in the visible control flow. Integration role: instruction-cache control and coherence-related behavior coverage. Risks/study notes: comments imply a code-address relocation history; branch + iflush ordering is the main study point.

## `sources/binutils-gdb/sim/testsuite/bfin/c_cactrl_iflush_pr_pp.s`
Purpose: Variant of the previous test using `IFLUSH [P2++]`. Key items: same DSP setup/result expectations, plus post-increment on the pointer operand. Integration role: validates iflush side effects on address registers as well as cache-control semantics. Risks/study notes: visible `CHECKREG p2` is commented out, so pointer-update verification is incomplete in this snippet.

## `sources/binutils-gdb/sim/testsuite/bfin/c_calla_ljump.s`
Purpose: Control-flow regression for `JUMP.L` to and from a subroutine-like label. Key items: `INIT_R_REGS 0`, `JUMP.L SUBR`, `JUMP.L JBACK`, and proof that code after the first jump in `SUBR` is not executed. Integration role: long-jump semantics and branch-target correctness. Risks/study notes: minimal but clear.

## `sources/binutils-gdb/sim/testsuite/bfin/c_calla_subr.s`
Purpose: Basic `CALL`/`RTS` regression. Key items: call to `SUBR`, `R1.L = 0x1111` inside, and check that post-`RTS` dead code is not executed. Integration role: subroutine call/return correctness. Risks/study notes: simplest callable-control-flow test in this set.

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc2dreg.s`
Purpose: Tests moving condition code into/from general registers and toggling it. Key items: `CC = Rn`, `Rn = CC`, repeated `!CC`, and expected scalarized boolean values in `R0`-`R7`. Integration role: CC register-transfer semantics. Risks/study notes: concise and easy to diagnose.

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc2stat_cc_ac.S`
Purpose: Exhaustive truth-table test for interactions between `CC` and `AC0`, in both directions and with `=`, `|=`, `&=`, `^=` operators. Key items: `test.h` masks `_AC0`, `_CC`, `_SET`, `_UNSET`; `ASTAT` write/readback is central. Integration role: executable truth table for status-bit logic. Risks/study notes: extremely valuable reference for bitwise status-register semantics.

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc2stat_cc_an.s`
Purpose: Same truth-table style test for `CC` and `AN`. Key items: raw hex `ASTAT` values `0x00/0x02/0x20/0x22` and bidirectional `CC`/`AN` logic operators. Integration role: condition/status bit transfer semantics. Risks/study notes: unlike some `test.h`-based files, this one encodes bit positions directly.

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc2stat_cc_aq.s`
Purpose: Truth-table regression for `CC` and `AQ`. Key items: `ASTAT` values using `0x40 (X)` for `AQ`, and bidirectional `=`, `|=`, `&=`, `^=` cases. Integration role: status-bit interaction coverage for the AQ flag. Risks/study notes: paired structure makes it easy to compare across status bits.

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc2stat_cc_av0.S`
Purpose: Truth-table regression for `CC` and `AV0` with `test.h` symbolic masks. Key items: checks of both reading `AV0` into `CC` and writing `CC` into `AV0`, with logical compound assignments. Integration role: precise `ASTAT` semantics for overflow flag 0. Risks/study notes: good study file when implementing symbolic status logic.

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc2stat_cc_av1.S`
Purpose: Same as `cc_av0` but for `AV1`. Key items: `test.h` masks and full operator matrix in both directions. Integration role: overflow-flag-1 semantics coverage. Risks/study notes: compare with `av0` to ensure symmetric handling unless architecture says otherwise.

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc2stat_cc_az.s`
Purpose: Truth-table regression for `CC` and `AZ`. Key items: raw `ASTAT` patterns `0x00/0x01/0x20/0x21`, and full bidirectional logical-operator coverage. Integration role: zero-flag transfer semantics. Risks/study notes: compact but high-value for flag logic correctness.

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc_flag_ccmv_depend.S`
Purpose: Dependency/stall regression where `CC` set by various producers is consumed by `ccmov` instructions around ALU, MAC, and shift ops. Key items: mixed sources of `CC` (`R7`, comparisons, `A0==A1`, `A0<A1`), conditional moves into data and pointer registers, and final `CHECKREG` state. Integration role: pipeline dependency correctness for condition-code consumers. Risks/study notes: excellent study file for cross-pipeline `CC` hazards.

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc_flagdreg_mvbrsft.s`
Purpose: Tests `CC` produced by `cc2dreg`/`ccflag` and then consumed by conditional moves, branches, and rotate/shift instructions. Key items: two main blocks, branch split `LABEL1/LABEL2`, and later rotate tests after `CC` changes. Integration role: dependency and control-flow interaction coverage. Risks/study notes: combine with the `_s1` and `_sn` variants to understand increasing complexity.

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc_flagdreg_mvbrsft_s1.s`
Purpose: More complex hazard regression mixing `CC`, DSP MAC/ALU/shift, conditional moves, branches, and pointer-register writes. Key items: `INIT_P_REGS 0`, accumulator ops before and after `CC` production, and two major validation blocks. Integration role: deeper scheduler/dependency coverage than the base file. Risks/study notes: this is a good “integration” stress test for conditional execution.

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc_flagdreg_mvbrsft_sn.s`
Purpose: Hazard regression extended with DAG/register moves (`I0`, `M0`, `P*`), bit operations, MACs, branches, and conditional moves. Key items: mixed general/pointer/index registers, `BITCLR`, `I0 += M0`, accumulator ops, and post-branch pointer checks. Integration role: high-coverage dependency test spanning many execution units. Risks/study notes: one of the most integration-heavy files in the group; failures likely indicate pipeline/control dependency bugs rather than one opcode.

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc_regmvlogi_mvbrsft.s`
Purpose: Tests `CC` established through `ASTAT` writes and logical/bit-test instructions, then consumed by conditional moves, branches, and rotates. Key items: initial `ASTAT = R0/R1`, `BITTST`-derived `CC`, branch split, then a rotate-focused second block. Integration role: combines status-register moves, logical flag setting, and branch/ccmov consumers. Risks/study notes: narrower than the `flagdreg` variants but good for logic-originated `CC` paths.
