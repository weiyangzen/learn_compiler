# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-extract-256-128.c

## Purpose
This compile-only test verifies the exact codegen for extracting low and high 128-bit halves from LASX 256-bit vectors.

## Important APIs/Data Structures
- Wrappers `foo1_lo`, `foo1_hi`, `foo2_lo`, `foo2_hi`, `foo3_lo`, and `foo3_hi`.
- Builtins under test are the same extract helpers used by the runtime result test.
- `check-function-bodies` comment blocks define expected assembly sequences.

## Control Flow
- Each function loads a 256-bit argument and returns either the low or high 128-bit half.
- High-half variants are expected to include an `xvpermi.d` before extracting two 64-bit pieces back to GPRs.

## Dependencies
- `<lasxintrin.h>`.
- LoongArch64 target guard and LASX compile flags.

## Integration Points
- Codegen-focused partner to `vect-extract-256-128-result.c`.
- Covers return-value lowering from vector registers back to the ABI-visible 128-bit result form.

## Risks
- Exact body matching is brittle to benign backend refactors.
- The test checks one preferred lowering strategy rather than abstract correctness.

## Test/Build Signals
- `check-function-bodies`.
- Expected instructions include `xvld`, `xvpermi.d`, and `vpickve2gr.du`.
- Compile-only.
