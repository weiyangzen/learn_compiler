# Research: sources/gcc/libgcc/divmod.c

## Purpose
`divmod.c` supplies signed 32-bit division and modulus helpers by delegating the real arithmetic to an unsigned divide/modulo primitive. It exists so targets can reuse `__udivmodsi4` and keep signed handling small.

## Important APIs/data structures
- Extern dependency: `__udivmodsi4(unsigned long num, unsigned long den, int modwanted)`.
- Exported helpers: `__divsi3` for signed division and `__modsi3` for signed remainder.
- No custom structs or tables are used.

## Control flow
- `__divsi3` records whether the final quotient should be negative, negates negative operands, calls `__udivmodsi4(..., 0)`, then reapplies the sign.
- `__modsi3` preserves the sign of the dividend only, normalizes operands to positive values, calls `__udivmodsi4(..., 1)`, then reapplies the dividend sign to the remainder.

## Dependencies
- Depends entirely on a target-provided or separately compiled `__udivmodsi4`.
- Assumes C `long` matches the intended SI-mode width for this build.

## Integration points
- GCC-generated code references `__divsi3` and `__modsi3` when the target lacks direct signed divide/mod instructions.
- This source is part of libgcc’s arithmetic helper set and is linked only when those runtime calls are needed.

## Risks
- Negating the most negative signed value is a classic overflow edge case in C; this implementation follows long-standing libgcc practice but still relies on target/ABI expectations around two’s-complement behavior.
- Division-by-zero handling is entirely delegated to `__udivmodsi4`.

## Test/build signals
- The file is tiny and should compile whenever `__udivmodsi4` is available.
- Good validation signals are quotient/remainder sign tests, especially mixed-sign operands and minimum-value boundaries.
- Link failures against unresolved `__udivmodsi4` are the main build-time signal of missing integration.
