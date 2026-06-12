# Research: sources/cmake/Modules/CMake.cmake

## Purpose
`CMake.cmake` is a sentinel file used by the CMake executable itself to locate `CMAKE_ROOT`. It has no configurable logic and exists primarily as a fixed anchor in the module tree.

## Important APIs/Data Structures
- No functions, macros, or variables are defined.
- The only substantive content is a comment explaining that `cmake.cxx` depends on this file's presence.

## Control Flow
- There is no runtime control flow.
- The file participates indirectly when the CMake binary computes its module root and validates installation layout.

## Dependencies
- No `include(...)` dependencies.
- External dependency is the CMake executable source that hardcodes this path contract.

## Integration Points
- Integrated by the CMake binary, not by project `CMakeLists.txt`.
- Removal or relocation requires corresponding updates in the CMake source implementation.

## Risks
- The main risk is accidental deletion or relocation, which would break `CMAKE_ROOT` discovery for the executable.
- Because the contract is external to the module language, the failure mode would be bootstrap/runtime breakage rather than a normal CMake script error.

## Test/Build Signals
- There are no self-tests in the file.
- Build/install validation is indirect: a working CMake binary that can find its module tree is the signal that this sentinel path remains valid.
