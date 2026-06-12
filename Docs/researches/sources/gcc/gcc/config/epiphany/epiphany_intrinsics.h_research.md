# Research: sources/gcc/gcc/config/epiphany/epiphany_intrinsics.h

## Purpose
Provides lightweight intrinsic aliases for Epiphany fused multiply-add/subtract operations by mapping them onto GCC builtin `fmaf`.

## Important APIs/Data Structures
- `__builtin_epiphany_fmadd(a, b, c)` expands to `__builtin_fmaf(b, c, a)`.
- `__builtin_epiphany_fmsub(a, b, c)` expands to `__builtin_fmaf(-(b), c, a)`.

## Control Flow
There is no backend runtime logic here. The control path is frontend preprocessing:
1. User code includes the header.
2. Macro expansion rewrites Epiphany intrinsic spellings into generic GCC floating-point builtins.
3. Later optimization and instruction selection decide whether hardware FMA-like codegen is possible.

## Dependencies
- Depends entirely on GCC supporting `__builtin_fmaf`.
- Implicitly tied to Epiphany FP code generation and the `TARGET_FUSED_MADD` policy in `epiphany.h`.

## Integration Points
- User-facing intrinsic surface for C/C++ targeting Epiphany.
- Avoids adding custom builtin registration by reusing existing GCC builtin semantics.

## Risks
- Semantics are macro-based, not type-safe builtin declarations; argument evaluation and overload expectations follow macro rules.
- `fmsub` is expressed as negation plus FMA, so exact codegen depends on contraction and FP mode handling rather than a dedicated primitive.

## Test/Build Signals
- Build signal is simply successful header inclusion and expansion.
- Useful tests are compile-time checks that the macros type-check with `float` operands and codegen tests that verify expected fused operations when contraction is enabled.
