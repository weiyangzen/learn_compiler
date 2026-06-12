# Research: sources/cmake/Tests/RunCMake/XcFramework/find-library.cmake

## Purpose
Regression script that ensures `find_library()` prefers an `.xcframework` bundle over a sibling `.framework` when both names are available in the same search path.

## Important APIs/Data Structures
Uses `find_library`, `get_filename_component`, string comparison, and `message(FATAL_ERROR)`. The critical data items are `MYLIB_XCFRAMEWORK` and the computed `expected_path`.

## Control Flow
It searches for `mylib`, computes the expected XCFramework path relative to the binary tree, and fails if the discovered path does not match the XCFramework bundle.

## Dependencies
Depends on `RunCMakeTest.cmake` having copied a plain framework next to the XCFramework so the precedence rule is actually tested.

## Integration Points
Executed both as a normal RunCMake case and as a standalone `cmake -P` script command by the family driver.

## Risks
Search-order behavior can vary with platform and CMake internals, so this is a precise regression guard for that precedence rule.

## Test/Build Signals
Success means `find_library` returned the XCFramework path exactly, not the plain framework path.
