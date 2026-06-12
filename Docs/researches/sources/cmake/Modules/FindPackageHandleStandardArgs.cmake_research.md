# Research: sources/cmake/Modules/FindPackageHandleStandardArgs.cmake

## Purpose
`FindPackageHandleStandardArgs.cmake` is infrastructure for other find modules. It centralizes the common logic for `REQUIRED`, `QUIET`, version checks, version ranges, component handling, config-mode wrappers, failure messaging, and `_FOUND` variable assignment.

## Important APIs/data structures
- Public commands:
  - `find_package_handle_standard_args(...)`
  - `find_package_check_version(...)`
- Internal helpers/macros:
  - `_FPHSA_FAILURE_MESSAGE`
  - `_FPHSA_HANDLE_FAILURE_CONFIG_MODE`
- Parsed argument groups:
  - options: `CONFIG_MODE`, `HANDLE_COMPONENTS`, `NAME_MISMATCHED`, `HANDLE_VERSION_RANGE`
  - one-value: `FAIL_MESSAGE`, `REASON_FAILURE_MESSAGE`, `VERSION_VAR`, `FOUND_VAR`
  - multi-value: `REQUIRED_VARS`.
- State variables built during evaluation:
  - `MISSING_VARS`, `DETAILS`
  - `FOUND_COMPONENTS_MSG`, `MISSING_COMPONENTS_MSG`
  - `VERSION_MSG`, `VERSION_OK`.

## Control flow
`find_package_check_version()` is the lower-level version evaluator. It determines the active package context, validates argument usage, and compares a supplied version against either an exact version, minimum version, or version range requested by the outer `find_package()` call. It returns both a boolean and an optional message.

`find_package_handle_standard_args()` supports both the historical short signature and the modern keyword signature. It parses options, enforces basic argument validity, handles `CONFIG_MODE` by requiring `<Package>_CONFIG`, warns on package-name mismatches unless explicitly suppressed, and carries version-range warnings when unsupported.

It then evaluates each required variable for truthiness, constructs `MISSING_VARS` and a deduplicated details string, handles requested components by consulting `<Package>_<Component>_FOUND`, and invokes `find_package_check_version()` when a version variable is provided. On success it sets both mixed-case and uppercase `_FOUND` variables and delegates message deduplication to `find_package_message()`. On failure it emits either a fatal error or status message depending on `REQUIRED`/`QUIET`, with custom handling for config-mode failures and considered config files.

## Dependencies
- `FindPackageMessage.cmake`.
- CMake package-context variables such as `CMAKE_FIND_PACKAGE_NAME`, `<Package>_FIND_VERSION`, `<Package>_FIND_COMPONENTS`, and config-mode consideration lists.

## Integration points
- Nearly every classic `Find*.cmake` module in this tree uses this module for standardized reporting.
- `CONFIG_MODE` makes it suitable for wrapper modules around `find_package(... NO_MODULE)`.
- Component logic assumes upstream modules set `<Package>_<Component>_FOUND`.
- It sets both `<Package>_FOUND` and `<PACKAGENAME>_FOUND` for compatibility.

## Risks
- Required-variable checks use CMake truthiness, so empty strings or invalid cache values can alter package status in subtle ways.
- Component success depends on consistent naming from caller modules.
- Version comparison behavior is constrained by how `find_package()` populates its `_FIND_VERSION*` variables.
- The module emits author warnings for mismatched package names and version-range support gaps; wrappers must opt out explicitly when intentional.

## Test/build signals
- `find_package_check_version()` is the key version-validation signal generator.
- The details string cached through `find_package_message()` is the message deduplication mechanism.
- Failure mode differs by `REQUIRED`: `message(FATAL_ERROR)` vs `message(STATUS)`.
- Successful use is visible when both case variants of `_FOUND` are set in parent scope.
