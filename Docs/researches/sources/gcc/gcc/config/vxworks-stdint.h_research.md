# Research: sources/gcc/gcc/config/vxworks-stdint.h

## Purpose
This header defines GCC’s `<stdint.h>` type-selection macros for VxWorks targets. It translates target word-size properties into the canonical fixed-width, least-width, fast-width, and pointer-sized integer type spellings used by GCC’s stdint machinery.

## Important APIs/data structures
- Type-selection macros such as `INT8_TYPE`, `UINT64_TYPE`, `INT_FAST16_TYPE`, `INTPTR_TYPE`, and `SIG_ATOMIC_TYPE`.
- `LONG_TYPE_SIZE`: the controlling target property for choosing `long` versus `long long` spellings on 64-bit quantities.

## Control flow
There is no runtime flow. The preprocessor chooses string literals for each standard integer family; conditional expressions based on `LONG_TYPE_SIZE == 64` select the 64-bit and pointer-sized type spellings.

## Dependencies
The header depends on GCC’s stdint generation framework interpreting these macros, and on target configuration providing `LONG_TYPE_SIZE`. It does not include system headers.

## Integration points
GCC uses these macros while generating or exposing `<stdint.h>` and related builtin type definitions for VxWorks targets. They need to align with `vxworks.h`’s size and pointer model decisions.

## Risks
If the underlying ABI changes but these spellings do not, user-visible typedefs will drift from the actual ABI. The fast-width choices are policy decisions as well as ABI facts, so performance-oriented assumptions could become stale.

## Test/build signals
Compile-time checks around `sizeof(intptr_t)`, `sizeof(int64_t)`, and signedness for VxWorks multilibs are the best signal. GCC’s existing stdint validation tests should also catch mismatches between these macros and backend type sizes.
