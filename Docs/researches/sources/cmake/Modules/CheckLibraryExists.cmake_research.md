# Research: sources/cmake/Modules/CheckLibraryExists.cmake

## Purpose
Implements `CHECK_LIBRARY_EXISTS`, a configure-time link probe that tests whether a library resolves a named function when linked from a specified search location.

## Important APIs/Data Structures
Public API: `macro(CHECK_LIBRARY_EXISTS LIBRARY FUNCTION LOCATION VARIABLE)`. Important data include `CHECK_LIBRARY_EXISTS_LIBRARIES`, optional `CHECK_LIBRARY_EXISTS_LINK_OPTIONS`, link-directory state, and the generated compile definitions used by the probe source.

## Control Flow
When the result variable is undefined, the macro constructs a temporary link context from the requested library name, optional required libraries, optional link options, and the supplied search location. It then uses `try_compile()` to build a tiny program that references the target function and caches the success or failure result.

## Dependencies
The module depends on an enabled C or C++ language, on `try_compile()`, and on the caller accurately specifying both the library identifier and any extra context needed to link it.

## Integration Points
Projects use it when platform library presence is the deciding factor for optional features or when probing non-default library paths.

## Risks
Like other link-only probes, it does not guarantee header declarations or ABI compatibility. Search-path mistakes and transitive dependency omissions can also turn a present library into an apparent failure.

## Test/Build Signals
The resulting cache variable captures the link test outcome, with configure messages reflecting pass or failure.
