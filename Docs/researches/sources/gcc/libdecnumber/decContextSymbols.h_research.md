# Research: sources/gcc/libdecnumber/decContextSymbols.h

## Purpose
`decContextSymbols.h` is a symbol-renaming shim for the context subsystem. Its role is to map the public `decContext*` API names to internal `__dec...` names when the code is compiled inside libgcc runtime builds.

## Important APIs/Data Structures
This file defines no runtime data structures and no callable functions by itself. Its substantive content is a set of preprocessor aliases guarded by `#ifdef IN_LIBGCC2`, including mappings for `decContextDefault`, `decContextSetStatus`, `decContextStatusToString`, and related helpers. It also remaps `DECPOWERS` and `DECSTICKYTAB`, indicating some context-adjacent tables are also subject to symbol namespacing.

## Control Flow
The only control flow is preprocessor-driven:

- The include guard `DECCONTEXTSYMBOLS` prevents duplicate macro definitions.
- If `IN_LIBGCC2` is not defined, the header is effectively inert.
- If `IN_LIBGCC2` is defined, every listed public symbol is redirected to a double-underscore-prefixed runtime name.

This means integration behavior changes at build time rather than runtime.

## Dependencies
The file is intentionally minimal and standalone. It depends only on being included before the actual declarations or definitions whose names it wants to rewrite. In practice, `decContext.h` pulls it in before the `extern` declarations, so the macro mapping affects the published prototypes.

## Integration Points
The header is an ABI integration layer between decNumber sources and GCC/libgcc runtime naming conventions. Any object built with `IN_LIBGCC2` sees the remapped names, allowing the same source base to serve both standalone library-style consumers and GCC runtime consumers without source duplication.

## Risks
This file relies on inclusion order. If declarations or definitions appear before this header is included, renaming will not apply consistently. It also assumes the `__dec...` symbols exist and are linked coherently across the runtime build; mismatch between renamed declarations and actual definitions would surface as link failures or duplicated symbols.

## Test/Build Signals
There are no runtime tests or executable code here. The main build signal is the `IN_LIBGCC2` gate, which clearly marks this file as a configuration header for a specific GCC runtime build path. Successful compilation and linkage under both `IN_LIBGCC2` and non-`IN_LIBGCC2` modes are the relevant validation targets.
