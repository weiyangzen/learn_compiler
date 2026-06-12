# Research: sources/cmake/Tests/RunCMake/XcFramework/create-library-visionos-simulator.cmake

## Purpose
Platform wrapper for the XCFramework library-creation matrix targeting visionOS Simulator.

## Important APIs/Data Structures
Primarily uses `include(create-library.cmake)` and, for some wrappers, pre-sets platform-specific deployment variables before the include.

## Control Flow
Applies any platform-specific pre-configuration and then defers all real work to `create-library.cmake` / `create-library-common.cmake`.

## Dependencies
Depends on the shared library recipe and on `RunCMakeTest.cmake` to supply the matching toolchain/sysroot arguments for this platform.

## Integration Points
One leaf of the `create_libraries(library)` matrix in `RunCMakeTest.cmake`.

## Risks
Small wrapper files like this are mostly sensitive to platform naming and deployment-target conventions rather than algorithmic bugs.

## Test/Build Signals
A passing run contributes the visionOS Simulator slice used later when bundling `mylib.xcframework`.
