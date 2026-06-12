# Research: sources/gcc/libdecnumber/decRound.h

## Purpose
This header declares the tiny rounding-mode support interface used by libgcc decimal-float tests and exposes a convenience macro for capturing the current decNumber rounding mode.

## Important APIs/Data Structures
The important surface is `DFP_INIT_ROUNDMODE(A)`, `__dfp_set_round(int)`, `__dfp_get_round(void)`, and `__decGetRound(void)`. There are no structs or enums defined locally; the file depends on `enum rounding` from `decContext.h`.

## Control Flow
This file is declarative. Callers either fetch the current mode with the macro/accessor or set it through the integer-coded setter.

## Dependencies
It includes `decContext.h`, so any consumer also inherits the central decNumber rounding enum definitions.

## Integration Points
`decRound.c` supplies the implementation. Decimal-float code that wants lightweight test-only rounding-state management can use this header without directly handling `decContext` objects.

## Risks
The API surface is intentionally narrow and nonstandard. Because the integer setter/getter use local FE-style codes rather than the raw `enum rounding` values, callers must know the expected mapping.

## Test/Build Signals
The header’s key signal is the `DFP_INIT_ROUNDMODE` macro, which shows the intended usage pattern. Validation depends on linking against `decRound.c` and verifying setter/getter symmetry.
