# Research: sources/cmake/Utilities/cmliblzma/common/tuklib_cpucores.h

## Purpose
This header declares the tuklib CPU-core counting helper and maps its public name through the tuklib symbol-prefix mechanism.

## Important APIs/Data Structures
- `#define tuklib_cpucores TUKLIB_SYMBOL(tuklib_cpucores)`: namespace remapping hook.
- `extern uint32_t tuklib_cpucores(void);`: exported function declaration.
- `TUKLIB_DECLS_BEGIN` / `TUKLIB_DECLS_END`: C/C++ linkage wrappers inherited from `tuklib_common.h`.

## Control Flow
There is no runtime logic. The header:
1. Includes `tuklib_common.h`.
2. Applies symbol remapping.
3. Declares the function inside C-linkage guards.

## Dependencies
- `tuklib_common.h` for type availability, namespace macros, and linkage wrappers.
- `tuklib_cpucores.c` for the implementation.

## Integration Points
- Consumers include this header to call `tuklib_cpucores` without caring whether the embedding project has prefixed tuklib symbols.
- The declaration is compatible with both C and C++ translation units.

## Risks
- As with other tuklib headers, inconsistent `TUKLIB_SYMBOL_PREFIX` settings across translation units can create link mismatches.
- The function contract does not describe fallback behavior, so callers need to know from implementation or documentation that `0` can mean failure.

## Test/Build Signals
- Successful linkage against `tuklib_cpucores.c` with and without a custom symbol prefix is the primary signal.
- C and C++ compile tests verify the declaration wrappers and symbol macro behave as intended.
