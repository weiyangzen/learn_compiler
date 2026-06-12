# Research: sources/gcc/libgcc/config/arc/ieee-754/arc600/divsf3.S

## Purpose
Implements `__divsf3` for plain ARC600 targets without the DSP or mul64 divide strategy. Instead of reciprocal multiplication, this version performs a bit-serial divide using ARC600-friendly instruction sequences.

## Important APIs/Data Structures
Exports `__divsf3` and carries an internal `__divdf3_support` label for the denormal and exceptional helpers shared by the body. A local exponent-mask constant and a denormal jump table `.Ldenorm_tab` drive output scaling and path selection.

## Control Flow
After unpacking sign, exponent, and fraction fields, the routine handles NaN/infinity cases, normalizes subnormals if needed, and enters staged quotient generation blocks `.Ldiv_23bit`, `.Ldiv_17bit`, `.Ldiv_10bit`, `.Ldiv_3bit`, and `.Ldiv_0bit`. The final section rounds to nearest-even and uses `.Linf_denorm` plus the jump table to route underflowed results into the right shortened divide suffix for denormal outputs.

## Dependencies
Depends on `../arc-ieee-754.h` for instruction aliases and register conventions. Unlike the reciprocal-based variants, it has no polynomial table generator dependency and instead leans on ARC600 integer divide-step idioms.

## Integration Points
Selected by `lib1funcs.S` specifically for ARC600 builds that do not use the DSP or mul64 divide implementations. It satisfies the standard libgcc `__divsf3` helper symbol used by generated code.

## Risks
The staged divide blocks and jump-table offsets are tightly coupled, so changing instruction counts can silently corrupt denormal returns. This file also duplicates much of the generic path structure but swaps in ARC600-specific divide-step pairs, which increases maintenance burden across variants.

## Test/Build Signals
The debug block compares against `__divsf3_c`, indicating expected bitwise compatibility. Tests should focus on denormal results routed through `.Ldenorm_tab`, signed-zero results, exceptional values, and quotient values that exercise each staged divide block.
