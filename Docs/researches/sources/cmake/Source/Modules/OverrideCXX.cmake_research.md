# Research: sources/cmake/Source/Modules/OverrideCXX.cmake

## Purpose
Applies the same AIX GNU workaround as `OverrideC.cmake`, but for initial C++ compiler flags.

## Important APIs/Data Structures
- Checks `"${CMAKE_SYSTEM_NAME};${CMAKE_CXX_COMPILER_ID}"`.
- Appends to `CMAKE_CXX_FLAGS_INIT`.

## Control Flow
Single conditional branch: when the host is AIX and the C++ compiler is GNU, append ` -pthread` to the initial C++ flags string.

## Dependencies
- Relies on `CMAKE_SYSTEM_NAME`, `CMAKE_CXX_COMPILER_ID`, and `CMAKE_CXX_FLAGS_INIT`.

## Integration Points
Participates in early toolchain setup so later targets inherit a thread-capable default C++ flag set.

## Risks
Like the C variant, this is a global workaround keyed to a specific platform/compiler combination. Future toolchain changes could make it stale.

## Test/Build Signals
Threaded C++ builds on AIX/GNU are the key validation target. The absence of side effects on other platforms is equally important because the file has no other logic.
