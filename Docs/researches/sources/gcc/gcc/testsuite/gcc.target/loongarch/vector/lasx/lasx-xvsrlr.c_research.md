# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsrlr.c

## Purpose
This file is a GCC LASX runtime correctness test for the variable-count `xvsrlr` intrinsics, which perform lane-wise logical right shifts with rounding on 256-bit vectors. It exercises the byte, halfword, word, and doubleword forms by building explicit input vectors, invoking the intrinsic under test, and checking the full 256-bit result against a hand-written expected vector.

## Important APIs/Data Structures
- `__lasx_xvsrlr_b`, `__lasx_xvsrlr_h`, `__lasx_xvsrlr_w`, `__lasx_xvsrlr_d`: the tested LASX intrinsics.
- `__m256i`: primary vector container for inputs, outputs, and expected results.
- `ASSERTEQ_64(__LINE__, expected, actual)`: validation macro from `../simd_correctness_check.h` used after every intrinsic call.
- Raw lane setup through casts such as `*((unsigned long *)&__m256i_op0[3]) = ...`: the test populates vector storage 64 bits at a time rather than using helper constructors.

## Control Flow
- `main` allocates a standard block of vector and scalar temporaries, though most scalar variables are unused boilerplate shared across LASX tests.
- Each test case follows the same pattern:
  1. Write four 64-bit chunks into `__m256i_op0` and `__m256i_op1`.
  2. Write the expected four 64-bit chunks into `__m256i_result`.
  3. Call one `__lasx_xvsrlr_*` intrinsic.
  4. Compare the result with `ASSERTEQ_64`.
- The file ends with `return 0;` after 33 assertion sites.

## Dependencies
- `#include <lasxintrin.h>` supplies the LASX intrinsic declarations and vector types.
- `#include "../simd_correctness_check.h"` supplies the equality-check macro and failure behavior.
- The DejaGNU directive `/* { dg-options "-mlasx -w -fno-strict-aliasing" } */` is part of the test contract:
  - `-mlasx` enables LASX code generation.
  - `-w` suppresses warnings from the low-level setup style.
  - `-fno-strict-aliasing` protects the pointer-punning initialization strategy.

## Integration Points
- This file plugs into GCC's `gcc.target/loongarch/vector/lasx` testsuite as a target-specific executable test.
- It relies on the shared SIMD correctness harness rather than embedding custom comparison logic.
- Coverage spans multiple element widths, so it helps validate both intrinsic lowering and runtime semantics for the `xvsrlr` family.

## Risks
- The test is value-driven, not property-driven: it checks many concrete cases but does not prove the full shift-count domain.
- There is no assembler scan, so incorrect instruction selection that still preserves semantics would not be caught here.
- The raw memory writes depend on the current vector object layout and on `-fno-strict-aliasing`.
- Unused boilerplate locals make the test harder to read and slightly obscure which state actually matters.

## Test/Build Signals
- Build signal: compilation must succeed with `-mlasx -w -fno-strict-aliasing`.
- Runtime signal: every intrinsic call is followed by `ASSERTEQ_64`; any mismatch should fail the test at the corresponding `__LINE__`.
- Coverage signal: 33 equality checks cover `b`, `h`, `w`, and `d` variants, including zero inputs, maximal values, mixed per-lane shift masks, and cases where the rounded logical shift should collapse to zero.
