# Research: sources/cmake/Tests/CxxOnly/cxxonly.cxx

## Purpose
Acts as an executable-side probe for `CxxOnly`, with `main` exercising the build configuration or linked APIs expected by this test case.

## Important APIs/Data Structures
- function `main()`
- string literal `libcxx1.h`
- string literal `libcxx2.h`
- string literal `Problem with libcxx1\n`
- include dependency `libcxx1.h`
- include dependency `libcxx2.h`
- include dependency `stdio.h`

## Control Flow
Execution starts in `main()`, with runtime branching via `if` statements.

## Dependencies
- header `libcxx1.h`
- header `libcxx2.h`
- header `stdio.h`
- sibling artifact `libcxx1.h`
- sibling artifact `libcxx2.h`

## Integration Points
- Referenced by `sources/cmake/Tests/CxxOnly/CMakeLists.txt`
- Touches sibling `sources/cmake/Tests/CxxOnly/libcxx1.h`
- Touches sibling `sources/cmake/Tests/CxxOnly/libcxx2.h`

## Risks
- Most runtime logic is minimal; the main risk is that the file encodes a very specific link/compile assumption for the surrounding CMake regression test.

## Test/Build Signals
- Contains `main()`, so successful compilation and link of the resulting executable is a direct signal.
- Header inclusion is part of the signal surface; missing include paths or incompatible declarations will fail early at compile time.
