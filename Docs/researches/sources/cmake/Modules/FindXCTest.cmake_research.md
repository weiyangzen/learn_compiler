# Research: sources/cmake/Modules/FindXCTest.cmake

## Purpose
This module finds Apple’s XCTest framework and `xctest` runner, then provides helper functions to create XCTest bundles and register them with CTest.

## Important APIs/Data Structures
- Result variables: `XCTest_FOUND`, `XCTest_INCLUDE_DIRS`, `XCTest_LIBRARIES`.
- Cache variable: `XCTest_EXECUTABLE`.
- Helper commands: `xctest_add_bundle(target testee ...)` and `xctest_add_test(name bundle)`.
- Bundle-specific target properties such as `XCTEST` and `XCTEST_TESTEE`.

## Control Flow
The module temporarily adjusts `CMAKE_FIND_ROOT_PATH` for Apple SDK cases where XCTest lives outside the normal sysroot search roots. It locates the framework headers and library, asks `xcrun --find xctest` for the test runner, and validates all three with FPHSA. If found, it defines helper functions. `xctest_add_bundle` creates a `MODULE` library configured as an XCTest bundle, links Foundation and XCTest, inspects the tested target’s type, and applies different host-loading behavior for frameworks, static libraries, or app bundles. `xctest_add_test` later registers the bundle with CTest.

## Dependencies
- `xcrun`.
- Apple/Xcode toolchain and SDK variables such as `CMAKE_OSX_SYSROOT`.
- `FindPackageHandleStandardArgs`.

## Integration Points
The module integrates package discovery with test-target generation. It bridges normal CMake targets, Xcode bundle semantics, and CTest registration, which makes it useful for mixed C/C++/Swift Apple projects still using XCTest.

## Risks
The helper logic assumes Apple bundle conventions and differentiates sharply between Xcode and non-Xcode generators. Incorrect sysroot setup or unsupported testee target types produce fatal errors. Cross-platform reuse is effectively nonexistent.

## Test/Build Signals
Discovery succeeds only when the framework headers, framework library, and `xctest` executable are all present. During bundle creation, additional signals are target-type checks, `CMAKE_OSX_SYSROOT` presence, and generator-specific bundle loader properties.
