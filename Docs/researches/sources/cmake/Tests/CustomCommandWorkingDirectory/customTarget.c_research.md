# Research: sources/cmake/Tests/CustomCommandWorkingDirectory/customTarget.c

## Purpose
This file belongs to the working-directory fixture that verifies custom commands run relative to the declared source directory and implements a small helper used by a local test target.

## Important APIs/data structures
- Function `customTarget()` is defined here.

## Control flow
- The implementation is shallow: `customTarget()` contains the file-local behavior used by the test.

## Dependencies
- Depends mainly on the sibling target wiring described by the local `CMakeLists.txt`.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/CustomCommandWorkingDirectory/CMakeLists.txt`.
- Shares its directory with `CMakeLists.txt`, which together define the fixture behavior.

## Risks
- The file is intentionally tiny, so the main risk is accidental breakage of the surrounding build wiring rather than complex internal state.

## Test/build signals
- Uses process exit codes as the primary pass/fail signal for the enclosing CTest case or build step.
