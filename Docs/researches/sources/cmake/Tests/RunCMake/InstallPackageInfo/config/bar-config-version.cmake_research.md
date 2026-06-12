# Research: sources/cmake/Tests/RunCMake/InstallPackageInfo/config/bar-config-version.cmake

## Purpose
This CMake script encodes a focused `config` test case. It uses commands such as `set, if, else, endif, elseif` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `set, if, else, endif, elseif`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `if, else, endif, elseif` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `config` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `set, if, else, endif, elseif`. File snapshot: set(PACKAGE_VERSION "1.3.5") if (PACKAGE_FIND_VERSION_RANGE) # Check for a version range
