# Chunk Research: chunk_370c930dc36c_0001

Source path: `sources/valgrind/none/tests/mips32/msa_fpu.c`
Line range: 1-4757

## Scope

This chunk is the opening slice of a Valgrind MIPS32 MSA/FPU test source. It defines the shared test data, global result buffers, inline-assembly test macros, and the beginning of `main()`. The visible runtime body is guarded by `#if defined(__mips_msa)`, initializes `msacsr` to zero, and then emits a long generated sequence of MSA floating-point instruction tests.

The covered `main()` range contains 4,399 visible `TEST_3RF(...)` invocations. They exercise three-register MSA floating-point operations over fixed float and double input vectors. Most instruction groups are complete 100-call sweeps; the final visible group, `fsueq.d`, is cut off at line 4757 with one remaining call on line 4758 outside this chunk.

## APIs And Data Defined

- Standard headers: `<stdio.h>` for `printf`, `<math.h>` for `isnan` and `fpclassify`, and `<stdlib.h>` for `abs`/`labs`.
- Global mutable outputs/state: `out[2]`, `msacsr`, `flt`, `flto`, `dbl`, and `reg`. These are shared by the macro-generated tests and printed as raw integer data.
- Test vectors:
  - `datad[]` stores 128-bit vector pairs of double-precision bit patterns, including infinities, signed zeroes, finite positives/negatives, tiny/subnormal-like values, qNaN, and sNaN.
  - `dataf[]` stores 128-bit vector groups of single-precision bit patterns with the same style of edge coverage.
  - `data16[]` stores halfword-style data, not consumed in this visible `TEST_3RF` sequence but likely used by later conversion/classification tests.
- `EPS` is `0.000001` and is used by reciprocal-square-root comparison helpers.
- Anonymous union globals `frsqrt_out` and `frsqrt_exp` provide shared 128-bit storage interpreted as two `unsigned long long`, two `double`, or four `float` lanes.
- Under `__mips_msa`, `withinEpsOfF()` and `withinEpsOfD()` compare approximate `frsqrt` results against expected values. They special-case NaN pairs and subnormal inputs, allowing one integer bit of tolerance for subnormal cases.
- Macro APIs defined in this chunk:
  - `TEST_3RF(instruction, data, offset1, offset2, WD, WS, WT)` executes a three-MSA-register instruction, stores the destination vector to `out`, captures MSA CSR, and prints destination/source vectors plus `msacsr`.
  - `TEST_3RF_3(...)` is a variant that loads destination, source, and target from three independent offsets and prints the original destination plus result.
  - `TEST_2RF(...)` executes a two-register MSA instruction and prints result/source data.
  - `TEST_2RF_FRSQRT_W(...)` and `TEST_2RF_FRSQRT_D(...)` execute approximate reciprocal-square-root instructions and print PASS/FAIL using the comparison helpers.
  - `TEST_MSA_FPU_REG32/64(...)` and `TEST_FPU_MSA_REG32/64(...)` probe register aliasing or transfer behavior between MSA vector registers and FPU registers.
- `main(int argc, char **argv)` is defined in this chunk. The parameters are unused in the visible range.

Visible instruction blocks start at these lines:

- `fmax.w` 359, `fmax.d` 459, `fmax_a.w` 559, `fmax_a.d` 659.
- `fmin.w` 759, `fmin.d` 859, `fmin_a.w` 959, `fmin_a.d` 1059.
- Ordered/condition compare families: `fcaf`, `fceq`, `fcle`, `fclt`, `fcne`, `fcor`, `fcueq`, `fcule`, `fcult`, `fcun`, `fcune` from lines 1159-3259.
- Signaling compare families: `fsaf`, `fseq`, `fsle`, `fslt`, `fsne`, `fsor`, `fsueq` from lines 3359-4757.

## Control Flow

The top-level flow is macro-generated and linear:

1. Global test vectors and macro definitions are compiled for all targets, but the MSA-specific helper functions and `main()` body are conditional on `__mips_msa`.
2. `main()` enters the `__mips_msa` block, declares `int i`, sets `msacsr = 0`, and comments that the rounding mode is not significant for this section.
3. Each `TEST_3RF` call expands to inline assembly that:
   - writes the current `msacsr` value into MSA control register `$1` with `ctcmsa`;
   - loads a 128-bit source vector from `data + offset1` into destination register `WD`;
   - inverts `WD` with `xori.b` to make stale destination contents visible if the tested instruction fails to overwrite lanes;
   - reloads `WS` from `offset1` and `WT` from `offset2`;
   - executes the requested MSA instruction string;
   - stores `WD` into global `out`;
   - reads MSA CSR `$1` back into `msacsr` with `cfcmsa`;
   - prints the result and operands.
4. The generated calls sweep input offsets in a regular grid. `.w` blocks use `dataf` offsets `0, 8, ..., 72`, giving ten 128-bit source vectors. `.d` blocks use `datad` offsets `0, 16, ..., 144`, also giving ten source vectors.
5. Each completed instruction group covers a 10-by-10 pairing of `offset1` and `offset2`, with varied MSA register selections including aliasing cases such as identical destination/source/target registers.

There are no loops in the visible generated test sequence despite the regular structure. The only branch-like behavior in this chunk is compile-time conditional compilation and PASS/FAIL conditionals inside the `frsqrt` macros, which are defined here but not invoked within lines 1-4757.

## State And Data Effects

- `out[0]` and `out[1]` are overwritten by every visible `TEST_3RF` invocation with the 128-bit destination vector produced by the tested instruction.
- `msacsr` is both input and output for every visible invocation. It is initialized to zero before the sequence, loaded into the MSA control register before each instruction, and overwritten with the post-instruction control status after each instruction.
- `datad`, `dataf`, and `data16` are read-only test fixtures in normal execution, though they are not declared `const`.
- The inline assembly clobbers `$t0` and `memory`. It also mutates MSA vector registers named by the macro call, but those registers are not visible to C except through stores to `out` or the FPU/MSA transfer macros.
- `flt`, `flto`, `dbl`, `reg`, `frsqrt_out`, and `frsqrt_exp` are defined in this chunk but not modified by the visible `TEST_3RF` calls. Later chunks likely use them through the other macro families.
- The output stream is a key test artifact: each macro prints deterministic text containing instruction name, register operands, raw vector values, and `msacsr`. Valgrind tests commonly compare this output against expected reference files.

## Dependencies

- Requires a MIPS toolchain with MSA assembler support. The inline assembly uses MIPS/MSA instructions and registers such as `ld.d`, `st.d`, `xori.b`, `ctcmsa`, `cfcmsa`, `$w0`-`$w31`, and `$f0`-`$f31`.
- Runtime execution of the main test body requires `__mips_msa`; otherwise the guarded body is skipped later in the file.
- Depends on C library math classification behavior for `isnan()` and `fpclassify()` in the `frsqrt` helpers.
- Depends on the exact layout and alignment of `unsigned long long` arrays when used as vector load sources. Offsets are byte offsets embedded into assembly addressing and are also reused in C indexing for printed operands.
- The source belongs to `sources/valgrind/none/tests/mips32`, so its observable behavior is likely tied to Valgrind's MIPS32 none/tests build rules and expected-output harness, though those harness files are outside this chunk.

## Risks And Invariants

- The inline assembly macro strings are architecture-specific and brittle. Register names are produced by preprocessor stringification, so changing macro argument spelling directly changes assembler operands.
- `TEST_3RF` assumes each tested instruction fully writes its destination lanes. The deliberate `xori.b` poisoning of `WD` before reloading `WS` is an invariant that helps reveal partial writes or incorrect destination handling.
- Input offsets must stay compatible with the data arrays and vector widths. `.w` calls use offsets divisible by 8 because `dataf` stores two 32-bit lanes per 64-bit word; `.d` calls use offsets divisible by 16 for pairs of doubles.
- The C code type-puns through pointer casts in the `frsqrt` comparison helpers, for example treating `unsigned long long*` data as `float*` or `double*` and reading float/double bit patterns through integer pointers. This is common in low-level tests but is sensitive to strict-aliasing assumptions, endianness, and word size.
- `withinEpsOfD()` uses `unsigned long` for 64-bit bit comparisons; this assumes the target ABI has a 64-bit `unsigned long`. On a 32-bit ABI, that would not faithfully hold a double bit pattern.
- NaN and subnormal behavior is explicitly part of the test surface. Host/compiler changes that canonicalize NaNs, flush subnormals, or alter floating classification could change expected output or PASS/FAIL behavior.
- `msacsr` is reused across calls after being read back from the previous instruction. Because it is not reset inside each macro call, exception/status bits may accumulate unless the architecture or instruction sequence clears them as intended.
- The generated register choices intentionally include aliasing between destination and sources. Simplifying them to a smaller pattern could miss hazards in Valgrind's MSA instruction implementation.

## Unresolved Cross-Chunk References

- The requested range ends before line 4758, the final `fsueq.d` call for offsets `144, 144`. The `fsueq.d` block is therefore incomplete in this chunk.
- `main()` continues after this range with `fsule.w` beginning at line 4759 and many additional MSA/FPU instruction families. The closing `#else`, `#endif`, and function return behavior are outside this chunk.
- `TEST_3RF_3`, `TEST_2RF`, `TEST_2RF_FRSQRT_W`, `TEST_2RF_FRSQRT_D`, and the MSA/FPU register-transfer macros are defined here but their invocation patterns are outside the visible range.
- `data16[]` and `reg` are defined here but have no visible use in lines 1-4757.
- Expected output files, Makefile integration, and any Valgrind-specific test annotations are outside this chunk, so the exact pass/fail oracle for the printed `TEST_3RF` lines cannot be verified here.
