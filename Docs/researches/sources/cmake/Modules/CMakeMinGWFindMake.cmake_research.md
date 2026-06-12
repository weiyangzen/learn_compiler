# Research: sources/cmake/Modules/CMakeMinGWFindMake.cmake

## Purpose
This helper locates `mingw32-make.exe` for MinGW-style generators on Windows. It is a focused build-driver selection module.

## Important APIs/data structures
The only significant variable is `CMAKE_MAKE_PROGRAM`, discovered by `find_program` using registry and common directory hints, then marked advanced.

## Control flow
The module searches for `mingw32-make.exe` in a few registry-derived or conventional MinGW and CodeBlocks installation locations. Once found, it caches the path and marks it advanced.

## Dependencies
It depends on a MinGW installation placing `mingw32-make.exe` in one of the hinted directories or otherwise on PATH. Registry lookups are Windows-specific.

## Integration points
MinGW generators include this helper so build invocation uses the expected make program. IDE helpers and later build tooling then consume `CMAKE_MAKE_PROGRAM` as the selected build driver.

## Risks
The path hints are relatively dated and may miss modern MinGW or MSYS2 layouts. There is also no verification that the found executable is compatible with the generator's expectations beyond matching the filename.

## Test/build signals
Success yields a non-empty `CMAKE_MAKE_PROGRAM` pointing at `mingw32-make.exe`. Failure usually appears later when CMake or the generator cannot invoke a make program.
