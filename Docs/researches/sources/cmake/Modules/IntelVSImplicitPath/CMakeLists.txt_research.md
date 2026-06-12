# Research: sources/cmake/Modules/IntelVSImplicitPath/CMakeLists.txt

## Purpose
This small test project reproduces Intel Fortran implicit library path discovery inside Visual Studio-style environments. It generates an `output.cmake` fragment during the build and attaches it to a sample library target.

## Important APIs/Data Structures
- `project(IntelFortranImplicit Fortran)` limits the test to the Fortran toolchain.
- `add_custom_command(OUTPUT output.cmake COMMAND ${CMAKE_COMMAND} -P .../detect.cmake)` generates a helper file.
- `add_library(FortranLib hello.f output.cmake)` forces the generated file into the target graph.

## Control Flow
Configure time declares a minimal Fortran project. Build time runs `detect.cmake` to inspect environment paths and write `output.cmake`, then builds `FortranLib` with that generated file present so later logic can consume the discovered implicit directory list.

## Dependencies
- Requires a working Fortran compiler and the sibling `detect.cmake` script.
- Depends on the environment seen by the build step, especially Visual Studio/Intel library path variables.

## Integration Points
- This appears to serve as a probe project for surrounding Intel/VS implicit path detection logic rather than end-user builds.
- The generated `output.cmake` is the contract handed to whatever higher-level detection includes or parses it.

## Risks
- There is no explicit dependency documentation inside the file, so failures surface indirectly through missing `output.cmake`.
- The sample target assumes `hello.f` exists in the same test bundle.
- Because detection happens in a custom command, environment differences between configure and build matter.

## Test/Build Signals
- A successful run produces `output.cmake` and builds `FortranLib`.
- If the custom command fails, the build graph will report a missing generated source or command failure.
