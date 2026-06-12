# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vavgr-1.c

## Purpose
This file validates the signed "average with rounding" LSX intrinsics. It checks that the rounded midpoint behavior differs appropriately from plain `vavg` for signed byte, halfword, word, and doubleword lanes.

## Important APIs and Data Structures
- `__lsx_vavgr_b`
- `__lsx_vavgr_h`
- `__lsx_vavgr_w`
- `__lsx_vavgr_d`
- `__m128i` vectors for inputs, outputs, and expected values.
- `ASSERTEQ_64` for result checking.

## Control Flow
The structure mirrors other LSX arithmetic tests: explicit constant setup, one intrinsic call, one assertion. Cases are grouped by lane width. The data emphasizes rounding-sensitive situations such as odd deltas, mixed zero/nonzero inputs, negative-looking values, and exact self-averages. Because the file is linear and case-by-case, a failure maps directly to a single source line.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGNU options: `-mlsx -w -fno-strict-aliasing`

## Integration Points
This is part of the LoongArch LSX runtime suite for GCC. It ensures frontend intrinsic naming, backend lowering, and execution all agree on signed rounded-average semantics.

## Risks
- The distinction between `vavg` and `vavgr` is only visible through expected constants; there is no inline explanation of the rounding rule.
- The test validates behavior, not emitted assembly.
- Unused generated locals are noisy and can distract from the four actual APIs under test.

## Test/Build Signals
- Requires LSX-enabled compilation.
- Correctness is established by runtime `ASSERTEQ_64` success.
- Cases with odd midpoints are especially important signals because they differentiate rounded from truncated averaging.
