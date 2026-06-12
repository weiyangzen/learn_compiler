# Research: sources/cmake/Tests/ComplexOneConfig/Executable/Sub1/NameConflictTest.c

## Purpose
This file belongs to the one-config Complex executable fixture section that keeps duplicate basenames in separate source paths and implements a small helper used by a local test target.

## Important APIs/data structures
- Function `NameConflictTest1()` is defined here.

## Control flow
- The implementation is shallow: `NameConflictTest1()` contains the file-local behavior used by the test.

## Dependencies
- Depends mainly on the sibling target wiring described by the local `CMakeLists.txt`.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/ComplexOneConfig/Executable/CMakeLists.txt`, `sources/cmake/Tests/ComplexOneConfig/Executable/complex.cxx`.

## Risks
- The file is intentionally tiny, so the main risk is accidental breakage of the surrounding build wiring rather than complex internal state.

## Test/build signals
- Uses process exit codes as the primary pass/fail signal for the enclosing CTest case or build step.
