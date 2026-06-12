# Research: sources/gcc/gcc/m2/gm2-gcc/m2builtins.h

## Purpose
`m2builtins.h` is the C/C++ declaration surface for the GM2 builtin bridge. It makes builtin lookup, builtin-call construction, and initialization available to other GCC bridge translation units.

## Important APIs/Data Structures
- Mirrors the public implementation APIs: builtin constant lookup, builtin type-info lookup, target existence queries, generic and specialized builtin call builders, huge-value helpers, and `m2builtins_init`.
- Uses `bool`, `tree`, and `location_t`.

## Control Flow
No local behavior exists. The declared lifecycle starts with `m2builtins_init`, after which callers may query or build builtin calls.

## Dependencies
- Depends on prior inclusion of GCC types and `<stdbool.h>`.
- Coupled directly to `m2builtins.cc`.

## Integration Points
- Shared by bridge files that need builtin-backed trees without going through the Modula-2 definition layer.
- Exposes C-only helpers such as `m2builtins_BuiltInHugeVal*`, which are not part of `m2builtins.def`.

## Risks
- Header drift from the implementation would be especially dangerous because callers may compile cleanly but bind to the wrong ABI if signatures changed subtly.
- The broad API surface increases coupling among bridge modules.

## Test/Build Signals
- Successful compilation and linkage of bridge units using builtins is the main signal.
- Runtime behavior is validated indirectly through codegen tests that exercise the exported helpers.
