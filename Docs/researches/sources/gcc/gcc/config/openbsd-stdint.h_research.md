# Research: sources/gcc/gcc/config/openbsd-stdint.h

## Purpose
This header defines the fixed-width integer, least-width integer, fast-width integer, max-width integer, signal-atomic, and pointer-sized type strings used for OpenBSD `<stdint.h>`/related target typing.

## Important APIs/data structures
- Macro string definitions for:
  - `SIG_ATOMIC_TYPE`
  - `INT8_TYPE` through `UINT64_TYPE`
  - `INT_LEAST8_TYPE` through `UINT_LEAST64_TYPE`
  - `INT_FAST8_TYPE` through `UINT_FAST64_TYPE`
  - `INTMAX_TYPE`, `UINTMAX_TYPE`
  - `INTPTR_TYPE`, `UINTPTR_TYPE`

## Control flow
There is no executable control flow. GCC target header composition consumes these macros while constructing target-specific standard integer typedefs and limits.

## Dependencies
- The file is standalone macro data and depends on inclusion context from GCC target headers that interpret these type-name strings.

## Integration points
- Used by OpenBSD target configurations that need consistent stdint type mappings.
- Pairs naturally with `openbsd.h`, which establishes the broader OpenBSD target environment.

## Risks
- Pointer-sized types are hard-coded to `long int`/`long unsigned int`, so this header assumes the OpenBSD target model where that is correct. A different data model would require an override.
- As a string-based interface, mistakes are only caught indirectly during target header generation or standard library compilation.

## Test/build signals
- Build signal is successful compilation of target headers and standard integer typedef consumers.
- Behavioral signals would appear in libc/GCC tests that validate widths and signedness of stdint-related typedefs.
