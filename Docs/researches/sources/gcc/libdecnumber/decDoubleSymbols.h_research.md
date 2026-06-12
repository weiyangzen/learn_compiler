# Research: sources/gcc/libdecnumber/decDoubleSymbols.h

## Purpose
`decDoubleSymbols.h` is the symbol-alias layer for the decimal64 API. It translates the public `decDouble*` names to internal `__decDouble*` names when building as part of libgcc.

## Important APIs/Data Structures
The file contains no runtime types or functions. Its substantive content is the exhaustive macro mapping of the decimal64 API surface, including arithmetic functions, conversion functions, classification helpers, and utility entry points such as `decDoubleVersion` and `decDoubleZero`.

## Control Flow
The behavior is entirely compile-time:

- The include guard ensures the alias set is defined only once.
- The mappings activate only when `IN_LIBGCC2` is defined.
- Because the header is included from `decDouble.h`, every subsequent declaration in that header sees the rewritten symbol names automatically.

No runtime branching or initialization occurs here.

## Dependencies
The header is standalone but depends on inclusion order to be effective. It must be processed before the function prototypes or definitions that use the `decDouble*` names. The surrounding build system must also define `IN_LIBGCC2` in the intended runtime configuration.

## Integration Points
This file is an ABI coordination point between libdecnumber source naming and GCC runtime linkage conventions. It ensures that both declarations in `decDouble.h` and definitions emitted via `decDouble.c` can be namespaced consistently for libgcc builds.

## Risks
Because the alias set is large, omissions are a real maintenance hazard. A newly added `decDouble*` API that is not mirrored here would behave differently under libgcc than under a normal build. As with other symbol-shim headers, inconsistent macro visibility across compilation units can cause unresolved symbols or duplicate exports.

## Test/Build Signals
There are no tests or code paths in this file. The practical validation target is a successful libgcc build and link that resolves every `decDouble` symbol through its internal alias. The size of the alias list is itself a build signal that the decimal64 API surface is broad and needs careful ABI maintenance.
