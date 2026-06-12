# Research: sources/cmake/Modules/TestForSTDNamespace.cmake

## Purpose
Detects whether the C++ standard library is exposed under `std::` and stores a compatibility-oriented negative flag, `CMAKE_NO_STD_NAMESPACE`.

## Important APIs/Data Structures
- `try_compile(CMAKE_STD_NAMESPACE SOURCES ${CMAKE_ROOT}/Modules/TestForSTDNamespace.cxx)`.
- Internal cache variable `CMAKE_NO_STD_NAMESPACE`.

## Control Flow
- Runs once when `CMAKE_STD_NAMESPACE` is undefined.
- Success sets `CMAKE_NO_STD_NAMESPACE=0`; failure sets `1`.
- Reports status via configure-time messages.

## Dependencies
- Depends on `${CMAKE_ROOT}/Modules/TestForSTDNamespace.cxx`.
- Requires C++ compilation support.

## Integration Points
- Intended for very old portability shims that may define `std` away for non-conforming compilers.

## Risks
- Inverted variable naming can confuse consumers.
- The check is obsolete for contemporary compilers but remains as compatibility ballast.

## Test/Build Signals
- Emits `Check for STD namespace` and `found`/`not found`.
- Stores an internal cache value for downstream configure logic.
