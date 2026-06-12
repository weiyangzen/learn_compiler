# Research: sources/cmake/Modules/Platform/BlueGeneQ-base.cmake

## Purpose
Blue Gene base platform definition that configures cross-compiling search policy and specialized static/dynamic executable link recipes.

## Important APIs/Data Structures
Defined entry points: macro `__BlueGeneQ_common_setup`, macro `__BlueGeneQ_setup_dynamic`, macro `__BlueGeneQ_setup_static`. Notable invoked helpers: `__BlueGeneQ_common_setup`. Key variables/properties: `CMAKE_SYSTEM_IGNORE_PATH`, `CMAKE_LINK_LIBRARY_SUFFIX`, `CMAKE_STATIC_LIBRARY_PREFIX`, `CMAKE_STATIC_LIBRARY_SUFFIX`, `CMAKE_SHARED_LIBRARY_PREFIX`, `CMAKE_SHARED_LIBRARY_SUFFIX`, `CMAKE_EXECUTABLE_SUFFIX`, `CMAKE_DL_LIBS`, `CMAKE_FIND_LIBRARY_PREFIXES`, `__BlueGeneQ_commlib_dir`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It iterates over languages, ABIs, configs, paths, or discovered files to accumulate settings or emit repeated rules.

## Dependencies
Dependencies are minimal and mostly limited to CMake built-ins plus whatever shared module is included upstream/downstream.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
The module encodes niche platform conventions that are difficult to exercise in mainstream CI, so regressions may persist until users on that platform report them.

## Test/Build Signals
Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
