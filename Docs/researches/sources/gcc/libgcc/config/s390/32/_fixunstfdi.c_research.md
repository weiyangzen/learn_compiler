# Research: sources/gcc/libgcc/config/s390/32/_fixunstfdi.c

## Purpose
Implements the 31-bit S/390 software conversion routine `_fixunstfdi` from floating-point input to unsigned 64-bit integer, including invalid-exception forcing on out-of-range inputs.

## Important APIs/Data Structures
- Functions: fexceptdiv, __fixunstfdi, SIGND, EXPD.
- Key macros/constants: EXPD, EXPONENT_BIAS, MANTISSA_BITS, PRECISION, SIGNBIT, SIGND, MANTD_HIGH_LL, MANTD_LOW_LL, FRACD_ZERO_P, HIGH_LL_FRAC_BITS, HIGH_LL_UNIT_BIT, HIGH_LL_FRAC_MASK.
- Types/data structures: int, unsigned, double_long.

## Control Flow
Entry logic is centered on `fexceptdiv`. Additional helpers in the same file include __fixunstfdi, SIGND, EXPD.

## Dependencies
- This file has no direct C-level dependencies beyond toolchain/assembler support.

## Integration Points
- Exposes libgcc/runtime entrypoints such as fexceptdiv, __fixunstfdi, SIGND, EXPD for compiler-emitted calls or runtime startup hooks.

## Risks
- The main risk is ABI drift between this target-specific file and the compiler/runtime code that assumes its exact semantics.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Test signal: covered by libgcc conversion and soft-fp regression tests that compare arithmetic/conversion results and exception behavior.
