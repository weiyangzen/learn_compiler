# Research: sources/cmake/Tests/ExportImport/Import/A/SubDirLink.c

## Purpose
Acts as an executable-side probe for `A`, with `main` exercising the build configuration or linked APIs expected by this test case.

## Important APIs/Data Structures
- function `main()`
- string literal `DEF_SubDirLinkAImportedForImport is not defined but should be!`
- string literal `DEF_SubDirLinkBImportedForImport is not defined but should be!`

## Control Flow
Execution starts in `main()`.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`

## Risks
- Most runtime logic is minimal; the main risk is that the file encodes a very specific link/compile assumption for the surrounding CMake regression test.

## Test/Build Signals
- Contains `main()`, so successful compilation and link of the resulting executable is a direct signal.
