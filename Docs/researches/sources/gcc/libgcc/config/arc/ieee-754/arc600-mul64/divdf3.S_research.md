# Research: sources/gcc/libgcc/config/arc/ieee-754/arc600-mul64/divdf3.S

## Purpose
Implements `__divdf3` for ARC600 targets that have `mulu64` support rather than the DSP accumulator instruction set. It performs double-precision division through reciprocal approximation, Newton-Raphson refinement, and final corrective rounding.

## Important APIs/Data Structures
Exports `__divdf3`, embeds `.Ldivtab` and `.L7ff00000`, and uses `__divdf3_support` as a secondary label. Unlike the DSP version, it relies on `mulu64` producing `mlo/mhi` directly without the extra accumulator macro wrappers.

## Control Flow
The entry path seeds an inverse from `.Ldivtab`, checks divisor exponent class, and branches to `.Ldenorm_dbl1` for subnormal or zero divisor processing. After reciprocal refinement and quotient multiplication, the function either returns on safe rounding or drops into exact remainder analysis, with separate exits for zero, infinity, NaN, underflow, and denormalization.

## Dependencies
Depends on `../arc-ieee-754.h` for word order and helper macros, and on ARC600 mul64 instructions for its wide products. The polynomial seed table is local assembly data rather than an external object reference.

## Integration Points
Included from `lib1funcs.S` when the build selects the ARC600 mul64 soft-float path. It fills the standard libgcc `__divdf3` ABI slot consumed by generated double-division code.

## Risks
The file is largely cloned from the ARC700-oriented algorithm, and even its comment notes that better use of 64-bit multiply results may be possible. That means correctness is mature, but performance and maintainability are constrained by subtle assumptions inherited from a different microarchitecture.

## Test/Build Signals
The disabled debug wrapper compares against `__divdf3_c`, showing the preferred oracle. Build validation needs a mul64-enabled ARC600 target and tests for denormal inputs, exponent extremes, `0/0`, `x/0`, `Inf/Inf`, and values that trigger the slow exact-rounding remainder path.
