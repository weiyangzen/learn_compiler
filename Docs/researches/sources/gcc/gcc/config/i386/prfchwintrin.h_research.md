# Research: sources/gcc/gcc/config/i386/prfchwintrin.h

## Purpose
This header provides the write-prefetch intrinsic `_m_prefetchw`. It is a lightweight compatibility layer that can be reached from either `immintrin.h` or `mm3dnow.h`.

## Important APIs/Data Structures
The single API is `_m_prefetchw(void *)`, implemented with `__builtin_prefetch` using write intent and the strongest locality hint in this file. There are no custom structs, enums, or typedefs.

## Control Flow
There is no runtime logic beyond the builtin call. Compile-time control is limited to the inclusion guard and the requirement that either `_IMMINTRIN_H_INCLUDED` or `_MM3DNOW_H_INCLUDED` must already be defined.

## Dependencies
The header depends on one of the umbrella headers being included first and on the generic GCC builtin `__builtin_prefetch`. It deliberately avoids target-specific temporary pragma scopes.

## Integration Points
`mm3dnow.h` includes this file directly, and the broader x86 intrinsic stack can also reach it through `immintrin.h`. It is one of the smallest bridging headers in the intrinsic hierarchy.

## Risks
Because the header is so small, the main risk is inclusion-order regression rather than algorithmic behavior. If the guard condition changes, users could start including it directly and bypass the intended public entry points.

## Test/Build Signals
Signals are simple compile tests: direct inclusion should fail, inclusion through `mm3dnow.h` or `immintrin.h` should work, and emitted code should continue to accept the builtin prefetch form.
