# Research: sources/gcc/gcc/m2/gm2-gcc/dynamicstrings.h

## Purpose
`dynamicstrings.h` is a minimal C header exposing just enough of the DynamicStrings runtime for GCC-side bridge code. It intentionally keeps the C surface tiny: one opaque string handle type and two functions.

## Important APIs/Data Structures
- Opaque handle: `typedef void *dynamicstrings_string`.
- Functions: `DynamicStrings_Mark` and `DynamicStrings_InitStringCharStar`.
- Uses the local `EXTERN` macro pattern to switch between declaration and definition mode.

## Control Flow
The header itself has no behavior. The exposed API implies two main operations:
1. Mark or preserve a runtime string object with `DynamicStrings_Mark`.
2. Initialize or convert a string from a C `char *` representation with `DynamicStrings_InitStringCharStar`.

## Dependencies
- No includes beyond header guards, so it is deliberately self-contained.
- Depends on the implementation of the DynamicStrings runtime elsewhere in the GM2 codebase.

## Integration Points
- C/C++ bridge files can refer to DynamicStrings without importing the full Modula-2 runtime headers.
- The opaque handle suggests interaction with garbage-collected or runtime-managed strings across the language boundary.

## Risks
- The API is underspecified here; ownership and encoding rules are not visible.
- `void *` handles make misuse easy in C/C++ callers.
- The extremely narrow surface means callers may be tempted to make assumptions about runtime layout that this header does not guarantee.

## Test/Build Signals
- Successful compilation of bridge code is the main build signal.
- Runtime validation should focus on string lifetime and conversion correctness across the C/Modula-2 boundary.
