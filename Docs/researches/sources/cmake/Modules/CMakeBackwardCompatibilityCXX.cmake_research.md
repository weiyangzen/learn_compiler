# Research: sources/cmake/Modules/CMakeBackwardCompatibilityCXX.cmake

## Purpose
This module preserves pre-standard and early-standard C++ compatibility checks for legacy projects. It can discover ANSI C++ flags on older compilers and then runs a series of feature/header namespace checks expected by historical codebases.

## Important APIs/Data Structures
- Optionally computes `CMAKE_ANSI_CXXFLAGS`.
- Includes `TestCXXAcceptsFlag`, `TestForANSIStreamHeaders`, `CheckIncludeFileCXX`, `TestForSTDNamespace`, `TestForANSIForScope`, and `TestForSSTREAM`.
- Uses cache-style results such as `CMAKE_NO_ANSI_FOR_SCOPE`, `CMAKE_NO_STD_NAMESPACE`, and related legacy toggles via the included test modules.

## Control Flow
- Entire body is skipped when `CMAKE_SKIP_COMPATIBILITY_TESTS` is true.
- Non-GNU compilers may be probed for explicit ANSI-mode flags, with an OSF-specific candidate string.
- The module temporarily appends discovered ANSI flags to `CMAKE_CXX_FLAGS`, runs the compatibility checks, and restores the original flags afterward.

## Dependencies
- Relies on the legacy test modules listed above.

## Integration Points
- Intended for very old C++ source trees that still conditionalize on these compatibility results.
- Operates through normal configure checks rather than through language-enablement state.

## Risks
- Obsolete by modern C++ standards; results are mostly relevant only for maintenance of old code.
- Temporarily mutating `CMAKE_CXX_FLAGS` is safe here but reinforces the global-flag style common in older CMake code.

## Test/Build Signals
- Signals come from the included test modules and any computed `CMAKE_ANSI_CXXFLAGS`.
- No separate success marker beyond the configured cache variables.
