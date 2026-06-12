# Research: sources/cmake/Modules/FindGLEW.cmake

## Purpose
`FindGLEW.cmake` resolves the OpenGL Extension Wrangler Library through a two-stage strategy: prefer upstream `GLEWConfig.cmake`, then fall back to classic module-mode probing for headers and shared or static libraries. It normalizes the result into CMake-style variables and imported targets.

## Important APIs/Data Structures
The module exposes `GLEW_FOUND`, `GLEW_VERSION*`, `GLEW_INCLUDE_DIRS`, `GLEW_LIBRARIES`, `GLEW_SHARED_LIBRARIES`, and `GLEW_STATIC_LIBRARIES`. Imported targets are `GLEW::glew`, `GLEW::glew_s`, and umbrella target `GLEW::GLEW`. Internal helper `__glew_set_find_library_suffix()` rewrites `CMAKE_FIND_LIBRARY_SUFFIXES` per platform and linkage mode. `SelectLibraryConfigurations.cmake` is used to merge debug and release discoveries.

## Control Flow
Execution starts with `find_package(GLEW CONFIG QUIET)`. If config mode succeeds, the module harvests include paths, link interface data, and import locations from `GLEW::GLEW`, derives shared vs static status from `GLEW_STATIC`, then returns early. The fallback path optionally requires Apple `OpenGL`, rewrites library suffix search rules, finds headers plus shared and static variants, restores the suffix list, parses `GL/glew.h` for version macros, validates with `find_package_handle_standard_args`, and finally creates imported targets matching the chosen linkage preference.

## Dependencies
Direct dependencies are `FindPackageHandleStandardArgs`, `SelectLibraryConfigurations.cmake`, and optionally `FindOpenGL` on Apple. The fallback logic also depends on environment hint `GLEW_ROOT` and user hint `GLEW_USE_STATIC_LIBS`.

## Integration Points
Projects consume this module through `find_package(GLEW)` and then link `GLEW::GLEW` or one of the concrete linkage targets. The config-mode branch interoperates with upstream-generated imported targets, while the fallback branch reconstructs equivalent targets for older or non-CMake installs.

## Risks
The module mutates `CMAKE_FIND_LIBRARY_SUFFIXES`; it restores the variable, but any unexpected early exit inside the fallback path would be fragile. The config-mode path assumes `GLEW::GLEW` properties are populated in a way compatible with this extraction logic. Static/shared detection on Windows depends on naming conventions and compile definitions rather than a more explicit package contract.

## Test/Build Signals
Positive signals are successful config-mode detection, valid `GL/glew.h` version parsing, and imported target creation for debug/release variants. Failure signals are missing include dir or library pair, missing Apple OpenGL framework in fallback mode, or verbose warnings that no concrete target (`GLEW::glew` / `GLEW::glew_s`) could be constructed.
