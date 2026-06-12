# Research: sources/cmake/Modules/CMakeBackwardCompatibilityC.cmake

## Purpose
This module populates old-style C compatibility cache variables and feature checks that earlier CMake-based projects expected, such as primitive type sizes, selected headers, endianness, X11 flags, and thread-library settings.

## Important APIs/Data Structures
- Uses `check_type_size` to populate values like `CMAKE_SIZEOF_INT`, `CMAKE_SIZEOF_LONG`, and `CMAKE_SIZEOF_VOID_P`.
- Uses `check_include_file` and `check_include_files` for header presence probes.
- Uses `test_big_endian`, `FindX11`, and `FindThreads`.
- Publishes cache variables including `CMAKE_X_CFLAGS`, `CMAKE_X_LIBS`, `CMAKE_THREAD_LIBS`, `CMAKE_USE_PTHREADS`, and related thread toggles.

## Control Flow
- Entire module is guarded by `if(NOT CMAKE_SKIP_COMPATIBILITY_TESTS)`.
- On multi-arch Apple builds it temporarily narrows `CMAKE_TRY_COMPILE_OSX_ARCHITECTURES` to one architecture because the compatibility checks are not universal-binary aware.
- Runs a series of configure checks, stores results, then restores the temporary Apple variable if it was injected.

## Dependencies
- Includes `CheckTypeSize`, `CheckIncludeFile`, `CheckIncludeFiles`, `TestBigEndian`, `FindX11`, and `FindThreads`.

## Integration Points
- Intended for legacy projects that still read these compatibility cache entries.
- Reuses standard configure-check modules rather than new language-enablement internals.

## Risks
- The module is explicitly backward-compatibility oriented and can produce noisy or obsolete checks for modern projects.
- The Apple universal-binary workaround is partial and warns users that the module does not really support that mode.

## Test/Build Signals
- Signals are the generated cache entries and the configure-check outputs from the included modules.
- A warning is emitted for unsupported Apple universal-binary scenarios.
