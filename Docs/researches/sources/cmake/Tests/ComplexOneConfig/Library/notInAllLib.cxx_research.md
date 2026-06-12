# Research: sources/cmake/Tests/ComplexOneConfig/Library/notInAllLib.cxx

## Purpose
This file belongs to the one-config Complex library fixture covering static/shared libraries, custom commands, and preprocessing and implements a small helper used by a local test target.

## Important APIs/data structures
- Function `notInAllLibFunc()` is defined here.

## Control flow
- The implementation is shallow: `notInAllLibFunc()` contains the file-local behavior used by the test.

## Dependencies
- Depends mainly on the sibling target wiring described by the local `CMakeLists.txt`.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/ComplexOneConfig/Library/CMakeLists.txt`.
- Shares its directory with `CMakeLists.txt`, `TestLink.c`, `create_file.cxx`, `empty.h`, `file2.cxx`, which together define the fixture behavior.

## Risks
- The file is intentionally tiny, so the main risk is accidental breakage of the surrounding build wiring rather than complex internal state.

## Test/build signals
- Uses process exit codes as the primary pass/fail signal for the enclosing CTest case or build step.
