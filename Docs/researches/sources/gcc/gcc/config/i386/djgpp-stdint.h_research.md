# Research: sources/gcc/gcc/config/i386/djgpp-stdint.h

## Purpose
Defines the underlying integer type model GCC should use for `<stdint.h>` on DJGPP/MS-DOS targets.

## Important APIs/Data Structures
- Exact-width, least-width, and fast-width integer type macros
- `INTPTR_TYPE`, `UINTPTR_TYPE`
- `SIG_ATOMIC_TYPE`

## Control Flow
There is no executable logic; the file is consumed by GCC's stdint-type generation machinery.

## Dependencies
Depends on the target header-generation path and the DJGPP ABI assumptions about `long` and `long long`.

## Integration Points
This header keeps GCC's internal view of fixed-width integer typedefs aligned with DJGPP headers and libraries.

## Risks
An incorrect type string would surface as ABI-visible `stdint.h` mismatches. The pointer-sized type choice is particularly important because DJGPP uses 32-bit pointers even though `long long` exists.

## Test/Build Signals
Preprocessor tests that inspect emitted `stdint.h` typedefs on DJGPP are the key validation path.
