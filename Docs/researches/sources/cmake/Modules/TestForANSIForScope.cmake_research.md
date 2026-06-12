# Research: sources/cmake/Modules/TestForANSIForScope.cmake

## Purpose
Checks whether the active C++ compiler implements standard `for`-init variable scoping and exposes the legacy result as `CMAKE_NO_ANSI_FOR_SCOPE`.

## Important APIs/Data Structures
- `try_compile(CMAKE_ANSI_FOR_SCOPE SOURCES ${CMAKE_ROOT}/Modules/TestForAnsiForScope.cxx)`.
- Internal cache result `CMAKE_NO_ANSI_FOR_SCOPE`, with `0` meaning standard scope support and `1` meaning legacy leaking scope.

## Control Flow
- If `CMAKE_ANSI_FOR_SCOPE` is undefined, it compiles the probe source.
- A successful compile sets `CMAKE_NO_ANSI_FOR_SCOPE` to `0`; failure sets it to `1`.
- Subsequent includes reuse cached state.

## Dependencies
- Depends on `${CMAKE_ROOT}/Modules/TestForAnsiForScope.cxx`.
- Requires a configured C++ compiler.

## Integration Points
- Intended for very old compatibility headers that redefine `for` when compilers leak loop variables outside the loop.
- Often consumed through configured headers rather than target properties.

## Risks
- The semantics are inverted between `CMAKE_ANSI_FOR_SCOPE` and `CMAKE_NO_ANSI_FOR_SCOPE`, which is easy to misuse.
- This is obsolete for modern compilers but still adds configure-time branching.

## Test/Build Signals
- Emits `Check for ANSI scope` and `found`/`not found`.
- Stores the result in the internal cache for reuse.
