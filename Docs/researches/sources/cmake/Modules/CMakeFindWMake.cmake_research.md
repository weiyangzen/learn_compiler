# Research: sources/cmake/Modules/CMakeFindWMake.cmake

## Purpose
This helper fixes `CMAKE_MAKE_PROGRAM` to the OpenFOAM-style `wmake` tool for generators or platforms that expect it. It is a minimal build-program selection shim.

## Important APIs/data structures
The only meaningful data item is the cached `CMAKE_MAKE_PROGRAM` string, set directly to `wmake` and marked advanced.

## Control flow
The file performs a direct cache assignment of `CMAKE_MAKE_PROGRAM` to `wmake` and hides the variable from normal cache views with `mark_as_advanced`. There is no search step or validation.

## Dependencies
The module depends on the external `wmake` program being available when the generator later invokes builds. It uses no helper modules or templates.

## Integration points
Generators that need `wmake` include this file so the rest of CMake knows which build driver to run. Downstream build invocation and IDE helpers simply consume `CMAKE_MAKE_PROGRAM`.

## Risks
Because there is no `find_program` or compatibility check, the configure step can succeed even when `wmake` is absent from PATH. Any mismatch is deferred to the actual build phase.

## Test/build signals
Success at configure time is just a cached `CMAKE_MAKE_PROGRAM` value of `wmake`. Real failure signals appear later when build invocation cannot find or execute `wmake`.
