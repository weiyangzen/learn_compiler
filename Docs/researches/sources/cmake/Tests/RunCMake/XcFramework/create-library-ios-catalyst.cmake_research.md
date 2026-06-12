# Research: sources/cmake/Tests/RunCMake/XcFramework/create-library-ios-catalyst.cmake

## Purpose
Platform wrapper for the XCFramework library-creation matrix targeting iOS Catalyst. It also hard-codes `CMAKE_OSX_DEPLOYMENT_TARGET "15.0"` before inclusion.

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
A passing run contributes the iOS Catalyst slice used later when bundling `mylib.xcframework`.
