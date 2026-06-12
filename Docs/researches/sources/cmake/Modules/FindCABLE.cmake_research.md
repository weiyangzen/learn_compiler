# Research: sources/cmake/Modules/FindCABLE.cmake

## Purpose
`FindCABLE.cmake` is a legacy find-module for the obsolete CABLE wrapper-generation toolkit. It supports projects that still call `find_package(CABLE)` by locating the `cable` executable, its include directory, and the `CableTclFacility` wrapper library, while also enforcing the newer policy-based removal path.

## Important APIs/data structures
- `cmake_policy(GET CMP0191 ...)` gates module availability. If the policy is `NEW`, the module aborts with `FATAL_ERROR`.
- `find_path(CABLE_BUILD_DIR cableVersion.h)` detects a CABLE build tree rather than an installed tree.
- `load_cache(...)` imports cached variables from the discovered build tree, especially `CABLE_LIBRARY_PATH` and `CABLE_EXECUTABLE_PATH`.
- `find_library(CABLE_TCL_LIBRARY ...)`, `find_program(CABLE ...)`, and `find_path(CABLE_INCLUDE_DIR ...)` publish the primary outputs.
- `_FindCABLE_testing` / `_FindCABLE_included` provide an internal test harness short-circuit used by CMake’s own module tests.

## Control flow
1. Check `CMP0191`; fail immediately if the module is policy-removed.
2. Exit early when running under the module test harness.
3. If `CABLE` is not already set, try to identify a build directory by searching for `cableVersion.h`.
4. If a build tree is found:
   - import selected cache entries from that tree,
   - search library and executable paths derived from imported variables or fallback build-tree subdirectories,
   - find headers from `CABLE_SOURCE_DIR`.
5. Otherwise, search the system `PATH` for `cable`, derive `CABLE_ROOT_BIN`, then locate headers and libraries relative to the executable.

This split means the module can work against both an uninstalled build tree and a conventional installed layout.

## Dependencies
- CMake built-ins: `cmake_policy`, `message`, `find_path`, `find_library`, `find_program`, `load_cache`, `get_filename_component`.
- Imported cache variables from an existing CABLE build tree.
- Legacy CABLE filesystem layout conventions such as `Executables`, `CableTclFacility`, and `include/Cable`.

## Integration points
- Intended for wrapper-generation builds that link `CABLE_TCL_LIBRARY` and include `CABLE_INCLUDE_DIR`.
- Depends on upstream CABLE-generated cache metadata when pointed at a build tree.
- Interacts with policy `CMP0191`, so its availability depends on the parent project’s policy settings.

## Risks
- There is no call to `find_package_handle_standard_args`; callers must infer success from whether the output variables are populated.
- The module assumes old CABLE directory conventions and may fail on repackaged distributions.
- `load_cache` imports state from another build tree, which can become stale or mismatched with the current configure environment.
- Because CABLE is effectively deprecated, consumers are at risk of carrying dead compatibility code instead of migrating to modern tooling.

## Test/build signals
- Hard failure under `CMP0191=NEW` is the clearest signal that this module is intentionally removed.
- Successful builds rely on downstream checks of `CABLE`, `CABLE_INCLUDE_DIR`, and `CABLE_TCL_LIBRARY`.
- No dedicated validation logic exists beyond configure-time searches, so incorrect cache imports can surface later as missing include or link errors.
