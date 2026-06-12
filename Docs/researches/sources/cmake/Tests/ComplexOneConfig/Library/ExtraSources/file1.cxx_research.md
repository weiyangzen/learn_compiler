# Research: sources/cmake/Tests/ComplexOneConfig/Library/ExtraSources/file1.cxx

## Purpose
This file belongs to the one-config Complex library fixture for source discovery via aux_source_directory and implements a small helper used by a local test target.

## Important APIs/data structures
- Function `file1()` is defined here.

## Control flow
- The implementation is shallow: `file1()` contains the file-local behavior used by the test.

## Dependencies
- Depends mainly on the sibling target wiring described by the local `CMakeLists.txt`.

## Integration points
- Shares its directory with `file1.h`, which together define the fixture behavior.

## Risks
- The file is intentionally tiny, so the main risk is accidental breakage of the surrounding build wiring rather than complex internal state.

## Test/build signals
- Uses process exit codes as the primary pass/fail signal for the enclosing CTest case or build step.
