# Research: sources/cmake/Modules/CMakeFindSublimeText2.cmake

## Purpose
This helper locates a Sublime Text executable and constructs an open-project command template for the Sublime Text extra generator. It is lightweight IDE integration code rather than a package finder.

## Important APIs/data structures
The key variables are `CMAKE_SUBLIMETEXT_EXECUTABLE` and `CMAKE_OPEN_PROJECT_COMMAND`. The search path list embeds common macOS and Linux installation directories for Sublime Text 2 and 3 style layouts.

## Control flow
The module runs `find_program` over a small set of candidate executable names and known install directories. If it finds a match, it sets `CMAKE_OPEN_PROJECT_COMMAND` to invoke the executable with `--project <PROJECT_FILE>`.

## Dependencies
It depends only on a locally installed Sublime Text executable being visible in the candidate paths or PATH. No other helper modules or templates are used.

## Integration points
The Sublime Text extra generator uses `CMAKE_OPEN_PROJECT_COMMAND` so generated project files can be opened directly from CMake-aware tooling. Once set, the variable becomes part of the generator's IDE integration surface.

## Risks
The module name reflects old branding and its hard-coded search paths are similarly dated, so newer install layouts may be missed unless the executable is already on PATH. It also does not validate that the discovered executable actually supports the `--project` flag shape expected by the generator.

## Test/build signals
Success is a non-empty `CMAKE_SUBLIMETEXT_EXECUTABLE` and an open-project command template. Missing IDE installations are silent here and only show up as absent project-opening integration.
