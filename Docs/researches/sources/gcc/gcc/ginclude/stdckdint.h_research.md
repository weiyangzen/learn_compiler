# Research: sources/gcc/gcc/ginclude/stdckdint.h

## Purpose
This header implements the C23 checked integer arithmetic interface `<stdckdint.h>`, giving callers overflow-detecting add, subtract, and multiply operations backed by GCC builtins.

## Important APIs/Data Structures
- Version macro `__STDC_VERSION_STDCKDINT_H__`.
- Operation macros `ckd_add`, `ckd_sub`, `ckd_mul`, each returning `_Bool` and storing the result through an output pointer.
- Optional `#include_next <stdckdint.h>` hook when the C library wants to extend the header.

## Control Flow
There is no runtime code beyond macro expansion. Each macro directly calls the corresponding `__builtin_*_overflow` routine and casts the builtin result to `_Bool`. The header then optionally chains to the libc implementation if `_LIBC_STDCKDINT_H` is not set and a next header exists.

## Dependencies
It depends on GCC overflow builtins and `__has_include_next`. There are no local includes.

## Integration Points
This header is designed to cooperate with libc rather than replace it completely, as shown by the include-next path. That makes it both a compiler-supplied standard header and an extension point for system libraries.

## Risks
Because the entire API is macro-based, argument side effects and pointer-type correctness remain the caller's responsibility. Portability also depends on a compiler that provides the overflow builtins and the include-next probe.

## Test/Build Signals
Compile and execute tests should verify both overflow detection and successful result writes for signed and unsigned integer types. Header-layer tests should also exercise the libc extension path.
