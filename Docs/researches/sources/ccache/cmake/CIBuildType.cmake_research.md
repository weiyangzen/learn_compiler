# Research: sources/ccache/cmake/CIBuildType.cmake

## Purpose
This module introduces a custom `CI` build type that mirrors `RelWithDebInfo` but keeps assertions enabled by stripping `-DNDEBUG`.

## Important APIs/Data Structures
- Cache variables created or overwritten: `CMAKE_CXX_FLAGS_CI`, `CMAKE_C_FLAGS_CI`, `CMAKE_EXE_LINKER_FLAGS_CI`, `CMAKE_SHARED_LINKER_FLAGS_CI`.
- It also rewrites the GUI documentation string for `CMAKE_BUILD_TYPE`.

## Control Flow
The module copies the `RelWithDebInfo` flag sets into `*_CI`, marks them advanced, updates the cache help string, then removes any `-DNDEBUG` or `/DNDEBUG` occurrences and strips surrounding whitespace.

## Dependencies
It depends on standard CMake build-type cache variables already existing. There are no external packages or tools involved.

## Integration Points
- Consumed when CI or developers select `-DCMAKE_BUILD_TYPE=CI`.
- Supports test-oriented release-like builds where optimizer settings are desirable but assertions must remain active.

## Risks
The regex only removes explicit `DNDEBUG` spellings, so unusual toolchain flag compositions could escape the cleanup. Overwriting cache entries with `FORCE` also means local customizations are replaced.

## Test/Build Signals
No standalone tests are present. The signal is whether a `CI` configuration behaves like `RelWithDebInfo` while preserving assertion-enabled behavior at runtime.
