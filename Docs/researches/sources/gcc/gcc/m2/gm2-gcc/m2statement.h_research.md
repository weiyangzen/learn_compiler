# Research: sources/gcc/gcc/m2/gm2-gcc/m2statement.h

## Purpose
`m2statement.h` is the C/C++ declaration surface for the GNU Modula-2 statement builder.

## Important APIs/data structures
- Declares the same major families implemented in `m2statement.cc`:
  - function/module lifecycle
  - call construction and retrieval of `last_function` / `param_list`
  - assignment and copy helpers
  - labels/gotos and conditional jumps
  - try/finally, cleanup, and builtin/asm support
  - set include/exclude helpers
- Uses `EXTERN` linkage macros to provide C linkage when compiled as C++.

## Control flow
- No executable logic is present.
- The header defines the order-sensitive builder surface that other gm2-gcc C++ modules must follow.

## Dependencies
- Requires GCC `tree`, `location_t`, and `bool` visibility from prior includes.
- Depends on `m2statement.cc` for implementation.

## Integration points
- Included by `m2statement.cc` itself and by helper modules such as `m2treelib.cc`.
- Provides the C++ half of the same contract exposed to Modula-2 through `m2statement.def`.

## Risks
- The API exposes state accessors (`SetParamList`, `GetParamList`, `SetLastFunction`, `GetLastFunction`), so cross-module misuse can violate the builder protocol.
- Signature drift between header and `.def` surface would create language-binding asymmetry.

## Test/build signals
- Build signal is straightforward inclusion and linkage across gm2-gcc sources.
- Runtime signal is indirect through successful statement lowering and compilation.
