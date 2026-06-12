# Research: sources/cmake/Modules/Platform/Android/abi-common.cmake

## Purpose
Android ABI fragment that contributes ABI-specific compile, PIE, or linker flags used by the shared Android compiler setup.

## Important APIs/Data Structures
Key variables/properties: `CMAKE_POSITION_INDEPENDENT_CODE`, `CMAKE_C_LINK_PIE_SUPPORTED`, `CMAKE_CXX_LINK_PIE_SUPPORTED`, `CMAKE_C_LINK_NO_PIE_SUPPORTED`, `CMAKE_CXX_LINK_NO_PIE_SUPPORTED`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables.

## Dependencies
External/runtime dependencies: `Android NDK layout/files`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
Android support is tightly coupled to historical NDK layouts and ABI tables, so stale assumptions can mis-detect toolchains or sysroots. Results are cached internally, which can preserve stale detection state across re-configures unless users clear the build tree or cache entries.

## Test/Build Signals
Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
