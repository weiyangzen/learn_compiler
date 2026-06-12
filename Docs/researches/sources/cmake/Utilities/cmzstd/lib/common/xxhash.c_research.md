# Research: sources/cmake/Utilities/cmzstd/lib/common/xxhash.c

## Purpose
`xxhash.c` is the instantiation unit for xxHash within `cmzstd`. It does not implement hashing logic directly; instead, it turns the header-only definitions in `xxhash.h` into concrete compiled symbols by defining the required implementation macros.

## Important APIs/data structures
- `XXH_STATIC_LINKING_ONLY` enables advanced/internal declarations from `xxhash.h`.
- `XXH_IMPLEMENTATION` causes `xxhash.h` to emit function definitions rather than declarations.
- The only direct dependency in this file is `#include "xxhash.h"`, so the actual hash APIs and state structures are owned by that header.

## Control flow
- There is no runtime control flow in this translation unit beyond static initialization performed by the compiler.
- At compile time, the two preprocessor defines alter `xxhash.h` so that including it produces the implementation bodies for the xxHash API.
- This pattern centralizes the emitted code in one translation unit and avoids multiple-definition problems in other includes of `xxhash.h`.

## Dependencies
- `xxhash.h` is the sole included file and contains the real API, state types, and implementation templates instantiated here.

## Integration points
- Any `cmzstd` code that calls xxHash links against the symbols materialized by this file.
- The use of `XXH_STATIC_LINKING_ONLY` suggests internal or advanced xxHash entry points may be used elsewhere in the vendorized zstd codebase even if they are not visible in the listed subset.
- Build systems must compile this file exactly once to avoid duplicate symbol definitions.

## Risks
- Because the file relies entirely on macro-driven header instantiation, accidental inclusion of `XXH_IMPLEMENTATION` in another translation unit would create ODR-like duplicate symbol failures at link time.
- Any local patch to `xxhash.h` changes behavior here indirectly, so this file offers no isolation from header-level regressions.
- The research value of this file is intentionally limited; meaningful behavioral analysis requires reading `xxhash.h`, which is outside the allowed subset for this task.

## Test/build signals
- Successful compilation and linking are the primary signals for this file.
- The concise comment block documents the intended build pattern, which can be validated by ensuring only one object file instantiates xxHash.
