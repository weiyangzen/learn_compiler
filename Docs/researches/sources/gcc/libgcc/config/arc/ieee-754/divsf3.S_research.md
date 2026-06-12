# Research: sources/gcc/libgcc/config/arc/ieee-754/divsf3.S

## Purpose
Implements the generic ARC `__divsf3` helper using iterative `divaw` instructions instead of the reciprocal-table method. It provides IEEE-754 single-precision division on targets where that divide-step instruction sequence is preferred.

## Important APIs/Data Structures
Exports `__divsf3` and defines a local support label named `__divdf3_support`. It uses a single exponent-mask constant and a byte-sized `.Ldenorm_tab` jump table that maps underflow shift counts to re-entry points in the staged divide pipeline.

## Control Flow
The entry unpacks both operands, rejects infinities and NaNs early, normalizes subnormal inputs, and computes exponent/sign state before launching into staged quotient-generation blocks `.Ldiv_23bit`, `.Ldiv_17bit`, `.Ldiv_10bit`, `.Ldiv_3bit`, and `.Ldiv_0bit`. The result is rounded to nearest-even, then `.Linf_denorm` and `.Ldenorm_tab` redirect underflowed outputs into the correct partially-completed divide stage for denormal results.

## Dependencies
Depends on `arc-ieee-754.h` for register aliases and ARC instruction abstractions. Unlike the reciprocal-based files, it has no embedded polynomial table.

## Integration Points
Included from `lib1funcs.S` as the generic single-precision divide body when the target is not using ARC600-specific variants. It provides the standard libgcc `__divsf3` symbol for compiler-emitted soft-float division.

## Risks
The jump-table offsets are positional and therefore brittle under instruction-count changes. Because exponent underflow handling jumps back into partially-executed divide blocks, the code is harder to audit than a simpler straight-line divider.

## Test/Build Signals
The disabled debug wrapper compares results against `__divsf3_c`, which is the intended oracle. Useful tests include denormal outputs, exact-zero quotients, NaN propagation, infinite operands, and values that enter each staged divide block and each denormal-table branch.
