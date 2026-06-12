# Research: sources/gcc/gcc/config/freebsd-stdint.h

## Purpose
Defines the canonical `<stdint.h>` underlying type mappings for FreeBSD targets, using the target's `LONG_TYPE_SIZE` to choose 32-bit vs 64-bit long-based spellings.

## Important APIs/Data Structures
- Fixed-width types: `INT8_TYPE` through `UINT64_TYPE`.
- Least/fast variants: `INT_LEAST*`, `UINT_LEAST*`, `INT_FAST*`, `UINT_FAST*`.
- Pointer and signal types: `SIG_ATOMIC_TYPE`, `INTPTR_TYPE`, `UINTPTR_TYPE`.

## Control Flow
This file is purely macro data. GCC's stdint-generation machinery consumes the definitions when synthesizing target headers.

## Dependencies
- Depends on `LONG_TYPE_SIZE` from the active target ABI.
- Used by GCC header-generation logic for system-independent `stdint` support.

## Integration Points
- Included in FreeBSD target configuration chains that need GCC-managed stdint types.
- Directly affects frontend-visible typedefs and ABI correspondence with the system C library.

## Risks
- Type spellings are ABI-critical; wrong selections would break interoperability with system headers and libraries.
- The `LONG_TYPE_SIZE` conditional must track the actual target model exactly.

## Test/Build Signals
- Relevant validation is preprocessing/compile tests for `stdint.h` typedef sizes on 32-bit and 64-bit FreeBSD targets.
- Bootstrap or libstdc++ failures can also expose inconsistencies here.
