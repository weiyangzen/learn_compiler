# Research: sources/gcc/gcc/config/arm/mmintrin.h

## Purpose
This header exists only to reject use of legacy WMMX/WMMX2 intrinsics. It intentionally fails compilation rather than providing declarations.

## Important APIs/data structures
- Include guard `_MMINTRIN_H_INCLUDED`
- Unconditional `#error WMMX/WMMX2 intrinsics are no-longer supported`

## Control flow
Preprocessor control flow is trivial:
- if the header is included, the include guard is set
- compilation immediately fails with the `#error`

## Dependencies
- No runtime or backend dependencies.
- Depends only on the preprocessor.

## Integration points
- Serves as a negative integration point for code that still attempts to include x86-style or legacy ARM WMMX intrinsic headers.
- Prevents stale codepaths from silently compiling against unsupported interfaces.

## Risks
- Any downstream code still expecting WMMX support will fail hard at include time.
- Because the file is intentionally minimal, its behavior is all-or-nothing.

## Test/build signals
- The expected signal is compile-time failure when included.
- Build-system or compatibility tests should ensure unsupported intrinsic use is caught early and with this explicit message.
