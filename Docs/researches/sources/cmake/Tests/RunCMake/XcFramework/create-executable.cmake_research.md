# Research: sources/cmake/Tests/RunCMake/XcFramework/create-executable.cmake

## Purpose
Consumer-side scenario that links a sample executable and a sample static library directly against the path stored in `MYLIB_LIBRARY`, which is typically an XCFramework chosen by the outer harness.

## Important APIs/Data Structures
Uses `enable_language(C)`, platform-specific Xcode attribute toggles, `add_executable`, `target_link_libraries`, and `add_library(STATIC)` for `myconsuminglib`. Important data is the `MYLIB_LIBRARY` path variable.

## Control Flow
The script configures signing/bitcode attributes for Apple platforms, builds `myexe` and `myconsuminglib`, and links both against `${MYLIB_LIBRARY}` as a raw path-based dependency.

## Dependencies
Depends on `myexe/myexe.c`, `myconsuminglib/myconsuminglib.c`, and the harness providing a valid XCFramework or framework/library path in `MYLIB_LIBRARY`.

## Integration Points
Used by many per-platform wrapper files in the `create-executable-*` matrix.

## Risks
Path-based linking tests the generator’s ability to resolve XCFramework slices. Failures may vary by platform, sysroot, or Xcode integration mode.

## Test/Build Signals
Successful builds show that CMake selected the correct XCFramework slice for the active platform/architecture.
