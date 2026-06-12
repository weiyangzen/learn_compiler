# Research: sources/gcc/gcc/config/i386/ssemath.h

## Purpose
This header changes the default floating-point math model for the i386 target family so SSE math is preferred when SSE2 is available. It is a policy override rather than a library or intrinsic API surface.

## Important APIs/Data Structures
The relevant interfaces are macro definitions: `TARGET_FPMATH_DEFAULT`, `TARGET_FPMATH_DEFAULT_P(x)`, and `TARGET_SUBTARGET32_ISA_DEFAULT`. Together they define the default scalar FP engine and the baseline 32-bit ISA feature mask used by the target.

## Control Flow
There is no runtime logic. The macros select `FPMATH_SSE` when the active ISA flags include SSE2 and otherwise fall back to `FPMATH_387`. The 32-bit ISA default macro also injects MMX, SSE, and SSE2 into the baseline subtarget feature set.

## Dependencies
The file depends on target macros and enums such as `TARGET_SSE2`, `TARGET_SSE2_P`, `FPMATH_SSE`, `FPMATH_387`, and `OPTION_MASK_ISA_*`. Those come from the surrounding i386 backend configuration.

## Integration Points
`i386-options.cc` reads these macros when deriving default ISA flags and FP math mode for option processing. This means the file directly influences code generation defaults even though it does not define any callable APIs.

## Risks
Changing default FP math behavior can alter numerical behavior, ABI expectations around intermediate precision, and optimization results. Because the file changes defaults indirectly through macros, regressions may only appear as target-option deltas or changes in generated code for code that never explicitly requested SSE math.

## Test/Build Signals
The strongest signal is the direct use of these macros inside option processing code such as `i386-options.cc`. Validation therefore comes from target option tests, generated-code diffs, and compile tests that check default ISA and FP math selection on 32-bit configurations.
