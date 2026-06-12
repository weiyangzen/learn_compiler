# Chunk Research: chunk_82cb166629a5_0003

Source: `sources/valgrind/none/tests/mips64/msa_fpu.c`
Line range: 9015-12217

## Scope Summary

This chunk is the tail of `main()` for the MIPS MSA/FPU test program. It starts in the middle of the rounding-mode-sensitive test loop opened earlier in the file, continues through the end of that loop, then runs standalone `frsqrt` tests for each rounding mode, register-overlap transfer tests between MSA vector registers and scalar FPU registers, the non-MSA fallback branch, and the final `return 0`.

The chunk contains no function or macro definitions. Its behavior is driven entirely by macro invocations defined earlier: `TEST_3RF`, `TEST_3RF_3`, `TEST_2RF`, `TEST_2RF_FRSQRT_W`, `TEST_2RF_FRSQRT_D`, `TEST_MSA_FPU_REG32`, `TEST_MSA_FPU_REG64`, `TEST_FPU_MSA_REG32`, and `TEST_FPU_MSA_REG64`.

## APIs And Test Surfaces

The visible test API is a macro-based inline-assembly harness:

- `TEST_3RF_3(...)` covers destructive three-register floating-point operations where destination, source, and third operand are loaded from independent offsets before executing the instruction and printing input/result state.
- `TEST_3RF(...)` covers three-register operations with two data offsets and an initialized/inverted destination value.
- `TEST_2RF(...)` covers unary/two-register operations with a single input offset and printed output state.
- `TEST_2RF_FRSQRT_W(...)` and `TEST_2RF_FRSQRT_D(...)` execute reciprocal-square-root estimate instructions, compare against expected bit patterns through tolerance helpers, and print `PASS`/`FAIL`.
- Register transfer macros validate FPU/MSA register aliasing or overlap behavior with `swc1`, `sdc1`, `lwc1`, `ldc1`, `copy_s.w`, `ld.d`, and `st.d`.

Instruction coverage in this chunk:

- `fmsub.w` on `dataf`: 612 visible invocations, continuing a larger series that started before line 9015.
- `fmsub.d` on `datad`: 1000 invocations.
- Short fixed three-register conversion/extraction groups: `ftq.h`, `ftq.w`, `fexdo.h`, `fexdo.w`, 9 invocations each.
- Rounding-sensitive unary/vector operations, 32 invocations each for `.w` and `.d` forms: `ffint_s`, `ffint_u`, `flog2`, `frint`, `frcp`, `fsqrt`, `ftint_s`, `ftint_u`, `ftrunc_s`, `ftrunc_u`, `fexupl`, `fexupr`, `ffql`, and `ffqr`.
- `frsqrt.w` and `frsqrt.d`: 128 invocations each, organized as 32 tests per explicit `msacsr` value.
- Register overlap/aliasing groups: 32 invocations each for MSA-to-FPU 32-bit, MSA-to-FPU 64-bit, FPU-to-MSA 32-bit, and FPU-to-MSA 64-bit transfers.

## Control Flow

Lines 9015-11559 are still inside a `for (i = 0; i < 4; i++)` loop opened before this chunk. That loop sets `msacsr = i` before running rounding-mode-sensitive tests. The chunk begins mid-`fmsub.w` sequence, so the active iteration and initial `msacsr` assignment are cross-chunk context.

Within the loop, control is linear: each macro invocation emits inline assembly, stores results to global scratch state, and prints a deterministic result line. There is no branching except inside macro-expanded comparison logic for `frsqrt`, which is not reached until after the loop.

After the loop closes at line 11559, the file runs four explicit `frsqrt` blocks:

- `msacsr = 0` at line 11562, then `frsqrt.w` and `frsqrt.d` tests.
- `msacsr = 1` at line 11692, then the same shape of tests with rounding-mode-specific expected values.
- `msacsr = 2` at line 11822, then the same shape of tests.
- `msacsr = 3` at line 11952, then the same shape of tests.

Lines 12085-12212 then run register overlap tests in four contiguous register sweeps from 0 through 31. Lines 12213-12215 are the `#else`/`#endif` branch for builds without `__mips_msa`, printing `"This test requires MSA extension.\n"`. Line 12216 returns success for both the MSA and fallback paths.

## State And Data

The chunk mutates and observes global state declared earlier:

- `msacsr`: written by the enclosing rounding-mode loop and by the explicit `frsqrt` blocks, passed to `ctcmsa $1`, then updated through `cfcmsa %2, $1` inside test macros.
- `out[2]`: scratch output buffer for most macro-expanded MSA results and for FPU-to-MSA 64-bit register transfer tests.
- `frsqrt_out` and `frsqrt_exp`: union-backed scratch buffers for expected and actual `frsqrt` vector values.
- `flt`, `flto`, and `dbl`: scalar scratch locations used by register overlap tests.

Input vectors come from global arrays defined before this chunk:

- `dataf` supplies packed single-precision values, including infinities, zeros, subnormals, finite values, and NaNs.
- `datad` supplies packed double-precision values with similar special cases.
- `data16` supplies halfword-oriented packed values for conversion/extraction tests such as `fexupl.w`, `fexupr.w`, `ffql.w`, and `ffqr.w`.

Offsets are compile-time constants embedded into inline assembly memory operands. `.w` sequences generally use offsets 0 through 72 in 8-byte steps; `.d` sequences use offsets 0 through 144 in 16-byte steps where the macro expects two 64-bit lanes.

## Dependencies

This chunk depends on:

- The `__mips_msa` preprocessor environment. Without it, almost all visible test code is excluded and only the fallback message runs.
- MIPS64 assembler support for MSA instructions and register names (`$w0` through `$w31`) plus FPU register names (`$f0` through `$f31`).
- Earlier macro definitions that provide all executable behavior and all `printf` formats.
- Earlier helper functions `withinEpsOfF` and `withinEpsOfD` for `frsqrt` expected-result checks.
- Standard C library headers from earlier in the file: `stdio.h` for output, `math.h` for floating classification/Nan checks, and `stdlib.h` for `abs`/`labs`.
- The exact layout and size of `dataf`, `datad`, and `data16`; macro offsets assume enough adjacent 64-bit words to print and load 128-bit vector values.

## Risks And Edge Cases

- The chunk starts mid-loop and mid-`fmsub.w` matrix. Reading or modifying it without earlier loop context can misinterpret `msacsr` setup and the intended fourfold repetition.
- Macro-expanded inline assembly uses stringified instruction and register operands. Any typo in register arguments or offsets becomes assembly-level behavior, not C type-checked behavior.
- Several tests intentionally use overlapping registers, such as identical `WD`, `WS`, and `WT`, to exercise aliasing behavior. These are easy to mistake for duplicate or redundant generated lines.
- `frsqrt` tests use hard-coded expected bit patterns that vary by rounding mode. The values differ by one or more low bits across `msacsr` blocks; changing rounding setup or tolerance helper semantics can flip PASS/FAIL output.
- The helper comparisons and macro code rely on type-punning through pointer casts and union storage defined outside this chunk. Strict-aliasing or ABI differences could affect portability outside the intended Valgrind/MIPS test context.
- The non-MSA fallback returns `0` after printing a skip-style message, so build/test infrastructure must treat output, not exit status, as the signal that MSA coverage did not run.

## Unresolved Cross-Chunk References

- The opening of the rounding-sensitive `for (i = 0; i < 4; i++)` loop and its `msacsr = i` assignment are before this chunk; lines 9015-11559 cannot be fully understood as standalone code.
- Earlier chunks contain the start of the `fmsub.w` test matrix and all previous rounding-mode-sensitive operations (`fadd`, `fsub`, `fmul`, `fdiv`, `fmadd`, etc.) that establish the broader test pattern.
- Macro definitions, global data arrays, and tolerance helpers are outside the requested range and are required to resolve exact assembly, output formatting, and expected-result comparison semantics.
- The generated expected-output baseline for this Valgrind test is not visible in this chunk, so the exact consumer of the printed lines must be resolved elsewhere in the test suite.
