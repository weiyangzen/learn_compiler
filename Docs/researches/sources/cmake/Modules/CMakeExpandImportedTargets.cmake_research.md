# Research: sources/cmake/Modules/CMakeExpandImportedTargets.cmake

## Purpose
This deprecated helper expands imported targets into concrete library paths for older `try_compile` and `try_run` call sites that could not consume imported targets directly. It recursively walks imported link interfaces and returns a flattened library list.

## Important APIs/data structures
The public entry point is `CMAKE_EXPAND_IMPORTED_TARGETS(result LIBRARIES ... [CONFIGURATION cfg])`. Internal working lists such as `_CCSR_REQ_LIBS`, `_CCSR_NEW_REQ_LIBS`, `_importedConfigs`, and `_linkInterfaceLibs` model the recursion frontier and the chosen imported configuration.

## Control flow
The function parses arguments, chooses a default configuration from `CMAKE_CONFIGURATION_TYPES` or `CMAKE_BUILD_TYPE`, and then repeatedly scans the requested libraries for imported targets. For each imported target it selects an imported configuration, replaces the target name with `IMPORTED_LOCATION_<cfg>`, appends any `IMPORTED_LINK_INTERFACE_LIBRARIES_<cfg>`, and repeats until no imported targets remain or the arbitrary 100-iteration guard is hit. A final pass strips any remaining imported target names and exports the flattened list to the caller.

## Dependencies
The module depends on target properties such as `IMPORTED_CONFIGURATIONS`, `IMPORTED_LOCATION_<cfg>`, and `IMPORTED_LINK_INTERFACE_LIBRARIES_<cfg>`, plus standard argument parsing via `cmake_parse_arguments`. It intentionally does not understand modern `INTERFACE_LINK_LIBRARIES` generator-expression semantics.

## Integration points
Legacy package or test code could use it before `try_compile` or `try_run` to turn imported targets into raw file paths. Modern CMake generally bypasses this module because those commands now accept imported targets natively.

## Risks
The recursion model predates policy `CMP0022 NEW` and ignores generator expressions, so it can under-expand or mis-expand modern interface link graphs. The 100-iteration guard prevents infinite loops but can also truncate expansion silently in pathological dependency graphs, leaving incomplete library lists.

## Test/build signals
The function either sets the caller's result variable to a flattened library list or fails immediately on unrecognized keywords. Practical failure symptoms are missing imported dependencies during later link steps or incomplete path expansion for packages that rely on newer target interface semantics.
