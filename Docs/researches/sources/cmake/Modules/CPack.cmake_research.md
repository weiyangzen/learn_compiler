# Research: sources/cmake/Modules/CPack.cmake

## Purpose
- Configures CPack packaging support for a project, sets generator defaults and package metadata, includes component-packaging support, and emits `CPackConfig.cmake` plus `CPackSourceConfig.cmake`.

## Important APIs/Data Structures
- Public-facing helpers inside the file include `cpack_set_if_not_set`, `cpack_encode_variables`, `_cpack_set_default`, `_cpack_escape_for_cmake`, `cpack_check_file_exists`, and `cpack_optional_append`.
- Central data are `CPACK_*` variables, the chosen config templates (`cpack_input_file`, `cpack_source_input_file`), output paths, component lists, and per-generator option variables.
- The module also uses several CMake policies (`CMP0133`, `CMP0161`, `CMP0172`, `CMP0206`) to select default packaging behavior.

## Control Flow
- On first inclusion it picks config templates, includes `CPackComponent`, resolves a relative `CPACK_PROJECT_CONFIG_FILE`, and populates a large set of default `CPACK_*` metadata from project variables and platform state.
- It conditionally assembles binary and source generator lists, computes component-install behavior, applies policy-dependent generator defaults, and encodes every `CPACK*` variable into `_CPACK_OTHER_VARIABLES_`.
- Finally it configures `CPackConfig.cmake`, rebinds source-package variables, re-encodes the variable set, and configures `CPackSourceConfig.cmake`.

## Dependencies
- Depends on `CPackComponent.cmake`, bundled template files under `${CMAKE_ROOT}/Templates`, many built-in packaging-related cache variables, and standard project metadata from the top-level configure.

## Integration Points
- Included from project `CMakeLists.txt` to enable `package` and `package_source` targets and to produce config files later consumed by the `cpack` executable.
- Works with component metadata appended later by `cpack_add_component`, IFW helpers, and project-specific `CPACK_PROJECT_CONFIG_FILE` logic.

## Risks
- The module is highly stateful: inclusion timing affects whether later component macros append directly into generated config files.
- Default generator and policy behavior changes with platform, current policies, and enabled languages, so packaging outputs can shift across CMake versions.
- Mis-set install destinations or missing resource files tend to surface late, during `cpack` execution rather than at initial configure time.

## Test/Build Signals
- Positive signals are generated `CPackConfig.cmake` and `CPackSourceConfig.cmake`, enabled packaging targets, and populated `CPACK_*` cache/config variables.
- Warnings appear for repeated inclusion and some policy compatibility cases; hard errors come from missing required files or malformed later packaging configuration.
