# Research: sources/cmake/Modules/Findosg_functions.cmake

## Purpose
This file centralizes the low-level search routines used by the legacy OpenSceneGraph find modules. It prevents each `Findosg*` module from duplicating the same environment-hint and debug/release library selection logic.

## Important APIs/data structures
- `OSG_FIND_PATH(module header)`: uppercases the module name and fills `<MODULE>_INCLUDE_DIR`.
- `OSG_FIND_LIBRARY(module library)`: searches for `<MODULE>_LIBRARY_RELEASE` and `<MODULE>_LIBRARY_DEBUG`, then normalizes them through `select_library_configurations()`.
- `OSG_MARK_AS_ADVANCED(_module)`: marks the cache variables for one module as advanced.
- Shared variable naming convention: the helper computes names like `OSGWIDGET_INCLUDE_DIR`, `OSGWIDGET_LIBRARY`, `OSGWIDGET_LIBRARIES`.

## Control flow
Each helper function follows a compact path:
- Convert the logical module name to uppercase.
- Call `find_path()` or `find_library()` with OSG-specific hints.
- In `OSG_FIND_LIBRARY`, run `select_library_configurations()` and explicitly push the resulting library variables back to the parent scope because the helper function would otherwise hide them.

## Dependencies
- Internal CMake module: `SelectLibraryConfigurations.cmake`.
- CMake commands: `string(TOUPPER)`, `find_path`, `find_library`, `mark_as_advanced`, `set(... PARENT_SCOPE)`.
- External hints: environment variables like `<MODULE>_DIR`, `OSG_DIR`, `OSGDIR`, `OSG_ROOT`.

## Integration points
Files such as `FindosgWidget.cmake` include this helper and call its functions directly. The helper’s variable naming convention is the contract that lets the caller hand off results to `find_package_handle_standard_args()` or other wrappers.

## Risks
- The lookup strategy is purely path/name based and predates imported-target or config-package conventions.
- `OSG_FIND_LIBRARY` assumes the release/debug suffix patterns `rd` and `d`; nonstandard naming may be missed.
- Parent-scope propagation is fragile if future callers expect additional variables besides the two explicitly re-exported ones.

## Test/build signals
The file has no standalone tests. The observable signal is whether downstream find modules receive populated `<MODULE>_LIBRARY` and `<MODULE>_LIBRARIES` values after `select_library_configurations()`. If those variables stay empty, the calling module will fail its package handle step.
