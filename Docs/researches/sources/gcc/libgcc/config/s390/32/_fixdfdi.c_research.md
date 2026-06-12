# Research: sources/gcc/libgcc/config/s390/32/_fixdfdi.c

## Purpose
Implements the 31-bit S/390 software conversion routine `_fixdfdi` from floating-point input to signed 64-bit integer without relying on 64-bit target mode support.

## Important APIs/Data Structures
- Functions: fexceptdiv, __fixdfdi, EXPD.
- Key macros/constants: EXPD, EXPONENT_BIAS, MANTISSA_BITS, PRECISION, SIGNBIT, SIGN, MANTD_LL, FRACD_LL, HIDDEND_LL, LLONG_MAX, LLONG_MIN.
- Types/data structures: int, unsigned, double_long.

## Control Flow
Entry logic is centered on `fexceptdiv`. Additional helpers in the same file include __fixdfdi, EXPD.

## Dependencies
- This file has no direct C-level dependencies beyond toolchain/assembler support.

## Integration Points
- Exposes libgcc/runtime entrypoints such as fexceptdiv, __fixdfdi, EXPD for compiler-emitted calls or runtime startup hooks.

## Risks
- The main risk is ABI drift between this target-specific file and the compiler/runtime code that assumes its exact semantics.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Test signal: covered by libgcc conversion and soft-fp regression tests that compare arithmetic/conversion results and exception behavior.
