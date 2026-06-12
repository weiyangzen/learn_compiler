# Chunk Research: chunk_913edfc915ba_0002

Source path: `sources/valgrind/none/tests/mips64/msa_fpu.c`  
Line range: 4758-9014

## Scope

This chunk is a large slice of the MIPS64 MSA floating-point test driver's `main` body. It contains generated-style invocations of the file-local test macros for MSA floating-point comparisons, classification, arithmetic, exponentiation, fused multiply-add, and the beginning of fused multiply-subtract coverage.

The range starts at the final `fsueq.d` test case from a group that began in the previous chunk. It then covers complete groups for `fsule.{w,d}`, `fsult.{w,d}`, `fsun.{w,d}`, `fsune.{w,d}`, `fclass.{w,d}`, `fadd.{w,d}`, `fmul.{w,d}`, `fdiv.{w,d}`, `fsub.{w,d}`, `fexp2.{w,d}`, `fmadd.{w,d}`, and the first 388 source invocations of `fmsub.w`. It ends in the middle of the `fmsub.w` matrix; the remaining `fmsub.w` tests and later instruction groups are outside this chunk.

There are 4,253 macro invocation lines in this range: 1,801 `TEST_3RF` calls, 64 `TEST_2RF` calls, and 2,388 `TEST_3RF_3` calls. Four non-test lines are also visible: the blank/comment boundary after `fclass.d`, the `for (i = 0; i < 4; i++)` loop header, and `msacsr = i`.

## APIs And Test Surface

This chunk does not define new C functions, types, or macros. Its API surface is the executable test matrix inside `main`, mediated by macros defined earlier in the same file:

- `TEST_3RF(instruction, data, offset1, offset2, WD, WS, WT)` is used for binary MSA FPU instructions. It loads two 128-bit vector operands from `data`, executes `instruction WD, WS, WT`, stores `WD` into the global `out`, reads MSA control/status into `msacsr`, and prints operands, result, and status.
- `TEST_2RF(instruction, data, offset, WD, WS)` is used for unary classification. It loads one vector operand, executes `instruction WD, WS`, stores `WD`, reads `msacsr`, and prints result/state.
- `TEST_3RF_3(instruction, data, offset1, offset2, offset3, WD, WS, WT)` is used for fused operations where `WD` is both an input accumulator and the destination. It loads `WD`, `WS`, and `WT` from three offsets before executing the instruction, then prints all three inputs plus the result.

The data operands are the global vectors declared before `main`: `dataf` for 32-bit float lanes and `datad` for 64-bit double lanes. Offsets are byte offsets into those arrays. The `.w` groups use offsets in 8-byte steps from `0` through `72`, giving ten 128-bit windows over paired `unsigned long long` values. The `.d` groups use offsets in 16-byte steps from `0` through `144`, also giving ten vector windows. Destination/source registers range across MSA registers `w0` through `w31`, including deliberate aliasing cases such as `WD == WS == WT` to test register overlap behavior.

Visible instruction groups by line:

- 4758: final `fsueq.d` case from the preceding unordered/equal comparison group.
- 4759-5558: complete unordered comparison predicate groups `fsule`, `fsult`, `fsun`, and `fsune`, each tested for `.w` against `dataf` and `.d` against `datad`.
- 5559-5622: unary floating-point classification groups `fclass.w` and `fclass.d`, one visible source call per destination register.
- 5627-6626: rounding-sensitive binary arithmetic and exponentiation groups `fadd`, `fmul`, `fdiv`, `fsub`, and `fexp2`, each tested for `.w` and `.d`.
- 6627-8626: complete fused multiply-add groups `fmadd.w` and `fmadd.d`.
- 8627-9014: beginning of `fmsub.w`, covering accumulator offsets `0`, `8`, `16`, and part of `24`.

## Control Flow

All code in this chunk is inside `main` and under the earlier `#if defined(__mips_msa)` guard. The opening comparison and classification section is straight-line code using the current `msacsr` value initialized before this chunk.

At line 5625, the chunk starts the "Rounding mode significant" section:

1. `for (i = 0; i < 4; i++)` iterates over four MSA rounding modes.
2. `msacsr = i` seeds the control/status register value for the next macro invocation.
3. Each test macro writes `msacsr` into MSA CSR with `ctcmsa`, executes one MSA FPU instruction, reads MSA CSR back with `cfcmsa`, and prints the resulting status.
4. The source calls from `fadd.w` onward are therefore executed four times at runtime, once for each rounding mode.

The loop body is not closed in this chunk. Control continues into the next chunk with more `fmsub.w` calls and whatever subsequent rounding-sensitive tests follow before the closing brace.

## State And Invariants

- Global `out[2]` is the shared result buffer. Every macro invocation overwrites it before printing.
- Global `msacsr` is both input state and output state. Before each instruction, the macro writes the current C value to MSA CSR; after execution, it updates the C variable from hardware. In the rounding-sensitive loop, `msacsr = i` resets that state once per loop iteration before the long instruction sequence.
- Global `dataf` and `datad` are immutable test fixtures in this chunk. Their bit patterns include infinities, signed zeroes, subnormals, finite positive/negative values, quiet NaNs, and signaling NaNs. The comparison and arithmetic groups rely on those special cases to exercise flags and predicate semantics.
- `TEST_3RF` intentionally initializes `WD` from `offset1`, bit-inverts it with `xori.b`, then reloads `WS` and `WT`; this helps expose instructions that accidentally preserve destination input when they should overwrite it. `TEST_3RF_3` does not invert `WD` because fused instructions consume `WD` as an accumulator.
- The printed output is the observable contract for Valgrind's MIPS64/MSA test. Any change to order, register choice, operand offsets, format string, or `msacsr` sequencing can change expected output files.
- Register alias cases are part of the coverage, not noise. Calls where `WD`, `WS`, and/or `WT` are the same register validate operand read-before-write behavior in the emulator/JIT and on real hardware.

## Dependencies

- Earlier lines define the global fixtures (`out`, `msacsr`, `dataf`, `datad`) and the test macros. This chunk cannot compile or run independently.
- The code depends on MIPS MSA assembler support and the `__mips_msa` compile-time feature guard. The macro bodies emit MSA instructions such as `ld.d`, `st.d`, `ctcmsa`, `cfcmsa`, `xori.b`, and the tested FPU instructions.
- Standard library dependencies are inherited from the top of the file: `stdio.h` for `printf`; `math.h` and `stdlib.h` support helper logic elsewhere in the file, although the visible lines only invoke macro-generated assembly and printing.
- The surrounding Valgrind test infrastructure supplies compiler flags, target architecture selection, and expected-output comparison. The exact expected text depends on hardware or Valgrind's MSA floating-point implementation matching these instruction semantics and status flags.

## Risks

- This is generated-style coverage with thousands of nearly identical calls. Manual edits can easily create silent holes in the operand matrix, duplicate a case, or disturb output order.
- The chunk crosses a behavioral boundary at line 5625. Treating all visible calls as straight-line tests would miss that `fadd` and later groups execute once per rounding mode, while the preceding comparison/classification groups do not.
- The chunk starts mid-group and ends mid-group. A per-file summary must avoid concluding that `fsueq.d` or `fmsub.w` coverage is complete from this range alone.
- `msacsr` carries exception/status bits through long sequences within each rounding-mode iteration. A prior test can affect the printed status of later tests unless the macro or outer loop resets state exactly as intended.
- Floating-point special values in `dataf` and `datad` make behavior sensitive to NaN propagation, signaling-NaN exception flags, signed zero, infinities, subnormal handling, and rounding mode. Emulator differences here are likely to show up as output drift.
- Inline assembly constraints only clobber `t0` and `memory`; the MSA registers are named explicitly inside assembly strings. Any compiler/assembler change that mishandles those fixed registers would affect many tests at once.

## Unresolved Cross-Chunk References

- Lines before 4758 are needed for the full `fsueq.d` matrix and for the definitions of all globals/macros used here.
- The start of `main`, the `#if defined(__mips_msa)` guard, declaration of `i`, and initial `msacsr = 0` are outside the chunk.
- Lines after 9014 are needed to finish the `fmsub.w` matrix, close the rounding-mode loop, and identify later rounding-sensitive instruction groups.
- Expected output files and test runner metadata are outside this source chunk, so this report cannot verify the canonical output text or platform-specific skips.
