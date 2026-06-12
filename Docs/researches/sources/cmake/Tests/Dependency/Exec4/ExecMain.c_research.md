# Research: sources/cmake/Tests/Dependency/Exec4/ExecMain.c

## Purpose
Acts as an executable-side probe for `Exec4`, with `main` exercising the build configuration or linked APIs expected by this test case.

## Important APIs/Data Structures
- function `main()`
- string literal `Dependency test executable ran successfully.\n`
- include dependency `stdio.h`

## Control Flow
Execution starts in `main()`.

## Dependencies
- header `stdio.h`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/Exec/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Dependency/Exec2/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Dependency/Exec3/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Dependency/Exec4/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/Dependency/Exec4/CMakeLists.txt`

## Risks
- Most runtime logic is minimal; the main risk is that the file encodes a very specific link/compile assumption for the surrounding CMake regression test.

## Test/Build Signals
- Contains `main()`, so successful compilation and link of the resulting executable is a direct signal.
- Header inclusion is part of the signal surface; missing include paths or incompatible declarations will fail early at compile time.
