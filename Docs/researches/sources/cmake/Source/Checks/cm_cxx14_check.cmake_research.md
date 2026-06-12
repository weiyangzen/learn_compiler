# Research: sources/cmake/Source/Checks/cm_cxx14_check.cmake

## Purpose
Implements the configure-time probe for the specific set of C++14 constructs CMake requires, not just nominal language-mode support.

## Important APIs/Data Structures
- Key result variables are `CMake_CXX14_WORKS` and `CMake_CXX14_BROKEN`.
- The script compiles `cm_cxx14_check.cpp` under `-DCMAKE_CXX_STANDARD=14` and filters a known `gets`-related diagnostic into a forced failure.

## Control Flow
- The probe first checks whether a C++14 standard-compile option exists for the compiler family.
- If the cached result is not already known, it runs `try_compile`, applies the known-diagnostic override, logs pass/fail output, and finally sets the broken flag when support is missing.

## Dependencies
- Depends on `cm_message_checks_compat.cmake` and the companion C++ probe source.

## Integration Points
- The result is used during top-level compiler capability assessment before enabling CMake code that assumes these constructs exist.

## Risks
- This is a heuristic feature gate tied to a curated compiler-id list and specific diagnostics, so it can age as compilers change behavior.
- It checks the project’s required subset of features, not the full standard library or runtime behavior.

## Test/Build Signals
- Signals are the cached `WORKS/BROKEN` variables and the compiler output appended to the normal CMake logs.
