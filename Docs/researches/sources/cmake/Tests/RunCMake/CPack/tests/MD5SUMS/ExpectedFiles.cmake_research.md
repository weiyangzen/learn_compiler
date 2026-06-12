# Research: sources/cmake/Tests/RunCMake/CPack/tests/MD5SUMS/ExpectedFiles.cmake

File profile: CMake script; 2 lines / 141 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper declares the package artifacts or extracted payload members that the enclosing RunCMake scenario expects to exist. It acts as the baseline contract for later verification steps.

## Important APIs/Data Structures
Key commands: `set()`. Representative data values: `1`, `/bar;/bar/CMakeLists.txt;/baz;/baz/CMakeLists.txt;/foo;/foo/CMakeLists.txt`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
The main dependency is the surrounding `CPack` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates with sibling `test.cmake` and `VerifyResult.cmake` files by defining the artifact names that the generated package set must satisfy.

## Risks
Hard-coded artifact names can become stale when generator naming rules change.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
