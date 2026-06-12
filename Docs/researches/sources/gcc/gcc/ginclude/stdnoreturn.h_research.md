# Research: sources/gcc/gcc/ginclude/stdnoreturn.h

## Purpose
This header implements `<stdnoreturn.h>` by exposing the `noreturn` spelling for the `_Noreturn` function specifier in C.

## Important APIs/Data Structures
- Macro `noreturn` mapped to `_Noreturn` in non-C++ mode.
- Include guard `_STDNORETURN_H`.

## Control Flow
There is no runtime logic. The only branch is the `__cplusplus` check that suppresses the macro in C++.

## Dependencies
It depends only on the compiler recognizing `_Noreturn` and on `__cplusplus` for gating.

## Integration Points
As part of GCC's installed headers, it offers source compatibility for standard C code. It does not participate in GCC middle-end internals.

## Risks
The surface is intentionally tiny, so the main risk is dialect mismatch: code expecting the macro in C++ will not get it, and code compiled with a compiler lacking `_Noreturn` support would fail immediately.

## Test/Build Signals
Compile-only tests in C and C++ are sufficient. The header's behavior is entirely about macro visibility.
