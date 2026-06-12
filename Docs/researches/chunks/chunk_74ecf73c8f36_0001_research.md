# Chunk Research: chunk_74ecf73c8f36_0001

Source path: `sources/valgrind/none/tests/mips64/msa_fpu.c`  
Line range: 1-4757

## Scope And Purpose

This chunk contains the start of Valgrind's MIPS64 MSA floating-point test source. It defines global test buffers, floating-point fixture data, helper comparators for approximate reciprocal-square-root output, macro-based inline-assembly test drivers, and the first large portion of `main`.

The active test code is guarded by `#if defined(__mips_msa)`, so these lines are meaningful only for MIPS targets whose compiler exposes MSA support. In this chunk, `main` initializes `msacsr` and then emits thousands of deterministic `TEST_3RF` cases for MSA floating-point max/min and comparison instructions. The chunk ends before `main` closes and cuts off the last `fsueq.d` case group.

## APIs And Entry Points

- `int main(int argc, char **argv)` starts at line 353. In this range it only executes under `__mips_msa`, initializes `msacsr = 0`, and then invokes many macro-expanded inline-assembly tests.
- `withinEpsOfF(float *p_out, float *p_exp, unsigned long long *data, unsigned offset)` is compiled only under `__mips_msa`. It compares four `float` lanes with NaN matching, subnormal tolerance by one integer bit pattern, and an absolute `EPS` tolerance.
- `withinEpsOfD(double *p_out, double *p_exp, unsigned long long *data, unsigned offset)` is the two-lane double variant of the same comparison idea.
- `TEST_3RF(instruction, data, offset1, offset2, WD, WS, WT)` is the only macro used by `main` in this chunk. It loads two MSA vector operands from fixture data, runs a three-register MSA floating-point instruction, stores the destination vector into global `out`, reads `msacsr`, and prints the input/output vector words.
- Additional macros are defined here but not exercised in this line range: `TEST_3RF_3`, `TEST_2RF`, `TEST_2RF_FRSQRT_W`, `TEST_2RF_FRSQRT_D`, `TEST_MSA_FPU_REG32`, `TEST_MSA_FPU_REG64`, `TEST_FPU_MSA_REG32`, and `TEST_FPU_MSA_REG64`. Later chunks likely use them for fused/three-source operations, unary operations, reciprocal-square-root validation, and MSA/FPU register-transfer tests.

## State And Fixtures

- `out[2]` is the shared 128-bit destination buffer used by most macro-expanded tests.
- `msacsr` is the MSA control/status register value. `main` sets it to zero, `TEST_3RF` writes it to MSA control register `$1` with `ctcmsa`, and then reads it back with `cfcmsa` after the tested instruction.
- `flt`, `flto`, `dbl`, and `reg` are global scalar scratch values. In this chunk `flt`, `flto`, and `dbl` are only used by register-transfer macros that are defined but not invoked; `reg` is declared but not used in the visible range.
- `datad[]` is a packed double fixture set containing negative/positive infinity, large finite values, subnormals, signed zero, ordinary finite values, qNaN, and sNaN encodings. Double tests use offsets in 16-byte vector units across this data.
- `dataf[]` is a packed single-precision fixture set stored as 64-bit words containing two 32-bit float encodings each. It includes infinities, subnormals, signed zero, finite values, qNaN, and sNaN.
- `data16[]` is a packed 16-bit fixture table. It is defined in this chunk but not used by visible invocations; later chunks may use it for half-precision or 16-bit lane tests.
- `frsqrt_out` and `frsqrt_exp` are anonymous-union globals used by reciprocal-square-root macros. They overlay two 64-bit words with `double[2]` and `float[4]`.

## Control Flow

The helper functions are straight-line comparators with special handling for NaN and subnormal lanes. `withinEpsOfF` compares lanes in a reordered mapping: output lanes `[2,3,0,1]` are compared against expected lanes `[0,1,2,3]`. `withinEpsOfD` compares output `[0,1]` against expected `[1,0]`. This lane rotation is important context for later `frsqrt` tests.

`TEST_3RF` expands to a scoped inline-assembly block:

1. Push assembler settings and use `.set noreorder`.
2. Load `msacsr` into MSA control register `$1`.
3. Move the fixture pointer into `$t0`.
4. Load the destination vector from `offset1`, invert it with `xori.b` as a dirty initial value, then load `WS` from `offset1` and `WT` from `offset2`.
5. Execute the supplied instruction string against `$WD`, `$WS`, and `$WT`.
6. Store `$WD` into global `out`.
7. Read MSA control register `$1` back into `msacsr`.
8. Print destination output, source operand words, and resulting `msacsr`.

`main` is a generated/expanded-style list of independent test cases. There are no loops in the visible test body despite `int i` being declared. Each invocation uses a fixed instruction, fixture table, byte offsets, and MSA vector register tuple. Register tuples intentionally include aliasing cases such as all operands sharing one register or destination matching a source, which tests translator behavior under register overlap.

## Instruction Coverage In This Chunk

All visible `main` invocations use `TEST_3RF`. Counts and line spans within this chunk are:

| Instruction | Cases | Lines |
| --- | ---: | --- |
| `fmax.w` | 100 | 359-458 |
| `fmax.d` | 100 | 459-558 |
| `fmax_a.w` | 100 | 559-658 |
| `fmax_a.d` | 100 | 659-758 |
| `fmin.w` | 100 | 759-858 |
| `fmin.d` | 100 | 859-958 |
| `fmin_a.w` | 100 | 959-1058 |
| `fmin_a.d` | 100 | 1059-1158 |
| `fcaf.w` | 100 | 1159-1258 |
| `fcaf.d` | 100 | 1259-1358 |
| `fceq.w` | 100 | 1359-1458 |
| `fceq.d` | 100 | 1459-1558 |
| `fcle.w` | 100 | 1559-1658 |
| `fcle.d` | 100 | 1659-1758 |
| `fclt.w` | 100 | 1759-1858 |
| `fclt.d` | 100 | 1859-1958 |
| `fcne.w` | 100 | 1959-2058 |
| `fcne.d` | 100 | 2059-2158 |
| `fcor.w` | 100 | 2159-2258 |
| `fcor.d` | 100 | 2259-2358 |
| `fcueq.w` | 100 | 2359-2458 |
| `fcueq.d` | 100 | 2459-2558 |
| `fcule.w` | 100 | 2559-2658 |
| `fcule.d` | 100 | 2659-2758 |
| `fcult.w` | 100 | 2759-2858 |
| `fcult.d` | 100 | 2859-2958 |
| `fcun.w` | 100 | 2959-3058 |
| `fcun.d` | 100 | 3059-3158 |
| `fcune.w` | 100 | 3159-3258 |
| `fcune.d` | 100 | 3259-3358 |
| `fsaf.w` | 100 | 3359-3458 |
| `fsaf.d` | 100 | 3459-3558 |
| `fseq.w` | 100 | 3559-3658 |
| `fseq.d` | 100 | 3659-3758 |
| `fsle.w` | 100 | 3759-3858 |
| `fsle.d` | 100 | 3859-3958 |
| `fslt.w` | 100 | 3959-4058 |
| `fslt.d` | 100 | 4059-4158 |
| `fsne.w` | 100 | 4159-4258 |
| `fsne.d` | 100 | 4259-4358 |
| `fsor.w` | 100 | 4359-4458 |
| `fsor.d` | 100 | 4459-4558 |
| `fsueq.w` | 100 | 4559-4658 |
| `fsueq.d` | 99 | 4659-4757 |

The covered instructions fall into three visible groups:

- Floating-point max/min operations: `fmax`, `fmax_a`, `fmin`, `fmin_a`, each for `.w` and `.d`.
- Quiet compare-style instructions with `fc*` prefixes: always-false, equal, less-or-equal, less-than, not-equal, ordered, unordered-or-equal, unordered-or-less/equal, unordered-or-less-than, unordered, and unordered-or-not-equal variants.
- Signaling compare-style instructions with `fs*` prefixes: always-false, equal, less-or-equal, less-than, not-equal, ordered, and the start of unordered-or-equal.

## Dependencies

- Standard library dependencies are `<stdio.h>` for output, `<math.h>` for `isnan`, `fpclassify`, and `FP_SUBNORMAL`, and `<stdlib.h>` for `abs`/`labs`.
- The code depends on GCC/Clang-style inline assembly and MIPS64 MSA assembler mnemonics/register syntax: `$wN`, `$fN`, `$t0`, `ld.d`, `st.d`, `ctcmsa`, `cfcmsa`, `xori.b`, `copy_s.w`, `lwc1`, `ldc1`, `swc1`, and `sdc1`.
- The active helper functions and `main` body depend on `__mips_msa`; non-MSA compilation skips the visible test body but still parses macro definitions.
- The tests depend on Valgrind's test runner comparing deterministic stdout/stderr output, although the runner and expected-output files are outside this chunk.

## Risks And Edge Cases

- The approximate comparators type-pun through pointer casts such as `*(unsigned *)&p_out[2]` and `*(unsigned long *)&p_out[0]`. That is common in low-level tests but can violate strict-aliasing assumptions in ordinary optimized C.
- `withinEpsOfD` uses `unsigned long` for 64-bit bit patterns. This assumes the target ABI has 64-bit `unsigned long`, which is true for common MIPS64 ABIs but is a portability constraint.
- `abs(p_out_int - p_exp_int)` and `labs(...)` operate after unsigned subtraction has already occurred. The intended "within one representable encoding" check is visible, but wraparound near zero/sign-boundaries would be risky if exercised outside the expected subnormal cases.
- `TEST_3RF` passes `msacsr` as an input-only inline-assembly operand even though the assembly writes back through `cfcmsa %2, $1`. A stricter compiler model would use an output or read-write constraint. The global/non-optimized test context may tolerate this, but it is a modeling risk.
- The macros clobber only `$t0` and `memory`, while the inline assembly mutates MSA registers and FPU registers named by macro parameters. The test intentionally names concrete architectural registers, but the compiler is not informed about those vector/FPU register clobbers.
- The fixture arrays are accessed by byte offsets embedded in inline assembly and by C-side `data[offset / 8 + ...]` printing. The visible offset ranges stay within `dataf` and `datad`, but correctness relies on keeping offsets aligned to the packed vector layout.
- The chunk contains generated-looking repetitive invocations. Manual edits to one case can silently alter expected stdout ordering or coverage density.

## Unresolved Cross-Chunk References

- `main` does not finish in this range. Return behavior, non-MSA behavior after the `#if`, later rounding-mode sections, and any loops or final status handling must be read from later chunks.
- The `fsueq.d` block is incomplete at the chunk boundary. Line 4757 is the penultimate visible case for offset pair `144,128`; the final `fsueq.d` case and the subsequent `fsule.w` block begin after this chunk.
- Macros defined but unused here (`TEST_3RF_3`, `TEST_2RF`, reciprocal-square-root macros, and FPU/MSA register-transfer macros) require later chunks to identify their actual instruction coverage and output contracts.
- `data16[]`, `flt`, `flto`, `dbl`, and `reg` are not meaningfully exercised in this chunk. Later chunks should determine whether they support half-lane tests, register-transfer tests, or other MSA/FPU interactions.
