# Research: sources/cmake/Tests/FindDevIL/Test/main.c

## Purpose
Acts as an executable-side probe for `Test`, with `main` exercising the build configuration or linked APIs expected by this test case.

## Important APIs/Data Structures
- function `main()`
- string literal `%d.%d.%d`
- string literal `Found DevIL version %s, expected version %s\n`
- include dependency `IL/il.h`
- include dependency `stdio.h`
- include dependency `string.h`

## Control Flow
Execution starts in `main()`.

## Dependencies
- header `IL/il.h`
- header `stdio.h`
- header `string.h`

## Integration Points
- Referenced by `sources/cmake/Tests/CxxSubdirC/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Dependency/Case1/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Dependency/Case5/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/FindDevIL/Test/CMakeLists.txt`

## Risks
- Most runtime logic is minimal; the main risk is that the file encodes a very specific link/compile assumption for the surrounding CMake regression test.

## Test/Build Signals
- Contains `main()`, so successful compilation and link of the resulting executable is a direct signal.
- Header inclusion is part of the signal surface; missing include paths or incompatible declarations will fail early at compile time.
