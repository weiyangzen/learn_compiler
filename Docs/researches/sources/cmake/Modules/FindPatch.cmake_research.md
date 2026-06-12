# Research: sources/cmake/Modules/FindPatch.cmake

## Purpose
`FindPatch.cmake` locates the `patch` executable and, in project role, exposes it as an imported executable target `Patch::patch`.

## Important APIs/data structures
- Public entrypoint: `find_package(Patch)`.
- Result variable: `Patch_FOUND`.
- Cache variable: `Patch_EXECUTABLE`.
- Imported target: `Patch::patch`.
- Internal vars: `_patch_path`, `_patch_role`, `_doc`.

## Control flow
The module seeds extra search paths on Windows for Git-distributed `patch` binaries, then calls `find_program(Patch_EXECUTABLE NAMES patch ...)`. On Windows it performs a second search over typical Git/GnuWin32 install suffixes. It marks the result advanced and reads the global `CMAKE_ROLE` property.

If the role is `PROJECT`, the executable is found, and `Patch::patch` does not already exist, the module creates an imported executable target with `IMPORTED_LOCATION` pointing at `Patch_EXECUTABLE`. Final package validation is handled by `find_package_handle_standard_args()`.

## Dependencies
- `FindPackageHandleStandardArgs.cmake`.
- `CMAKE_ROLE` global property for conditional target export.

## Integration points
- The module is useful in build rules that shell out to `patch` through `execute_process()` or `add_custom_command()`.
- The project-role gate avoids exposing the imported target in non-project roles such as script/package tooling contexts.

## Risks
- Search heuristics are focused on common Windows Git installs and may miss other distributions.
- Imported target creation is intentionally conditional on role, so consumers must not assume `Patch::patch` always exists even when `Patch_FOUND` is true.

## Test/build signals
- `find_program()` success is the core discovery signal.
- Presence of target `Patch::patch` indicates project-role integration is available.
- `find_package_handle_standard_args()` maps the executable discovery into `Patch_FOUND`.
