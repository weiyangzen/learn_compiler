# Research: sources/gcc/gcc/config/dragonfly-stdint.h

## Purpose
Supplies the DragonFly BSD target's canonical `<stdint.h>` type macro definitions for GCC. The header maps exact-width, least-width, fast-width, pointer-width, and `sig_atomic_t` types onto C type spellings appropriate for the platform's `LONG_TYPE_SIZE`.

## Important APIs/Data Structures
- Scalar type macros: `SIG_ATOMIC_TYPE`, `INT8_TYPE`, `INT16_TYPE`, `INT32_TYPE`, `INT64_TYPE`, and unsigned counterparts.
- Least/fast type aliases: `INT_LEAST*`, `UINT_LEAST*`, `INT_FAST*`, `UINT_FAST*`.
- Pointer-sized type macros: `INTPTR_TYPE` and `UINTPTR_TYPE`.
- `INT64_TYPE`, `UINT64_TYPE`, `INTPTR_TYPE`, and `UINTPTR_TYPE` branch on `LONG_TYPE_SIZE == 64`.

## Control Flow
There is no runtime behavior. The only control is preprocessor-level conditional expression use inside macro values, allowing the same header to support both 32-bit and 64-bit DragonFly configurations.

## Dependencies
- Requires `LONG_TYPE_SIZE` from the active target configuration.
- Consumed by GCC's stdint generation and builtin type-definition machinery.

## Integration Points
- Used when GCC synthesizes target type macros and headers for DragonFly targets.
- Complements the more general OS and ABI configuration in other DragonFly target files.

## Risks
- Type spellings are ABI-sensitive; incorrect `LONG_TYPE_SIZE` assumptions would misdefine public integer types.
- `INT_FAST8_TYPE` and related “fast” choices intentionally bias toward 32-bit integers, which is standard but policy-driven.

## Test/Build Signals
- No direct tests in the file.
- Validation comes from correct `<stdint.h>` definitions, successful target library builds, and ABI-consistent integer type sizes on DragonFly targets.
