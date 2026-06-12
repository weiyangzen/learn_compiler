# Research: sources/gcc/gcc/config/newlib-stdint.h

## Purpose
This header defines target-side integer type mappings for toolchains using newlib, including width selection rules that differ from simpler OS-specific mappings.

## Important APIs/data structures
- `STDINT_LONG32` policy macro, defaulting to `LONG_TYPE_SIZE == 32`.
- Macro definitions for fixed-width, least-width, fast-width, and pointer-width integer types.
- Width selection expressions consider `CHAR_TYPE_SIZE`, `SHORT_TYPE_SIZE`, `INT_TYPE_SIZE`, `LONG_TYPE_SIZE`, and `LONG_LONG_TYPE_SIZE`.
- `INTPTR_TYPE` is tied to `PTRDIFF_TYPE`, and `UINTPTR_TYPE` defaults to `SIZE_TYPE`.

## Control flow
Pure macro evaluation. The header uses nested conditional expressions to choose the first suitable underlying type name compatible with newlib’s width rules.

## Dependencies
- Consumed by GCC’s stdint generation machinery.
- Depends on target width macros and typedef-name macros such as `PTRDIFF_TYPE` and `SIZE_TYPE`.

## Integration points
- Shared across multiple newlib-based targets rather than a single OS port.
- Aligns GCC’s generated stdint view with newlib’s own conventions, including the special treatment of 32-bit `long`.

## Risks
- The logic is intentionally more permissive for 64-bit types than a strict `== 64` check; changing that would diverge from documented newlib behavior.
- Wrong `STDINT_LONG32` configuration would cascade into many typedef mismatches.

## Test/build signals
- Good validation includes generated header inspection and compile tests across targets with unusual integer width combinations.
- The comment about non-SPU behavior and `> 32` logic is an explicit maintenance signal for future changes.

