# Research: sources/cmake/Modules/FeatureSummary.cmake

## Purpose

`FeatureSummary.cmake` is a reporting module that turns package discovery state and project-defined feature flags into human-readable configure-time summaries. It is not a finder itself. Instead, it aggregates data from `find_package()` metadata and explicit `set_package_properties()` / `add_feature_info()` calls, then emits status text, writes files, fills variables, or aborts configuration when required package classes are missing.

## Important APIs/Data Structures

- `feature_summary(...)`
  The main public entry point. It accepts `WHAT`, optional output routing (`FILENAME`, `APPEND`, `VAR`), filtering (`INCLUDE_QUIET_PACKAGES`), fatal enforcement (`FATAL_ON_MISSING_REQUIRED_PACKAGES`), and title controls (`DESCRIPTION`, `DEFAULT_DESCRIPTION`, `QUIET_ON_EMPTY`).
- `set_package_properties(<PackageName> PROPERTIES ...)`
  Stores package metadata in global properties. Supported fields are `DESCRIPTION`, `URL`, `TYPE`, and `PURPOSE`.
- `add_feature_info(<name> <condition> <description>)`
  Appends a feature name to either `ENABLED_FEATURES` or `DISABLED_FEATURES` and stores its description.
- Compatibility shims:
  `set_package_info()`, `set_feature_info()`, `print_enabled_features()`, and `print_disabled_features()` are retained with deprecation warnings.
- Global properties are the core storage model.
  `FeatureSummary_PKG_TYPES`, `FeatureSummary_REQUIRED_PKG_TYPES`, and `FeatureSummary_DEFAULT_PKG_TYPE` define package-class taxonomy and required classes.
- Per-package/per-feature metadata is stored in `_CMAKE_<name>_*` global properties.
  Examples include `_TYPE`, `_DESCRIPTION`, `_URL`, `_PURPOSE`, `_QUIET`, `_REQUIRED_VERSION`, and `_TRANSITIVE_DEPENDENCY`.

## Control Flow

- Module initialization seeds defaults for package classes if callers have not already set them:
  `RUNTIME`, `OPTIONAL`, `RECOMMENDED`, `REQUIRED`, with `REQUIRED` treated as the default fatal class.
- `_FS_GET_FEATURE_SUMMARY()` normalizes the requested property set, derives an optional package-type filter, reads the corresponding global property list, removes duplicates, and formats each item.
- While formatting package entries, `_FS_GET_FEATURE_SUMMARY()`:
  resolves missing types via `FeatureSummary_DEFAULT_PKG_TYPE`,
  validates that the default type is actually declared,
  skips quiet packages unless explicitly requested or classified as required,
  skips transitive dependencies,
  and appends required version, description, URL, and one or more purpose lines.
- `feature_summary()` parses arguments, validates `WHAT`, synthesizes section titles, and then either:
  handles a single category directly, or
  expands `ALL` / multi-part requests into an ordered sequence of sections.
- After text generation, `feature_summary()` routes output to a file, a variable, or `message(STATUS ...)`.
- If a requested “not found” section corresponds to one of the required package classes and the section is non-empty, `feature_summary()` remembers that state and can finish with `message(FATAL_ERROR ...)`.
- `set_package_properties()` validates package types against `FeatureSummary_PKG_TYPES` and only allows type promotion to a higher-priority class, never demotion.
- `add_feature_info()` evaluates conditions with policy-sensitive behavior:
  under `CMP0183 NEW`, it evaluates full condition syntax with `cmake_language(EVAL CODE ...)`;
  otherwise it falls back to older list/split behavior and can issue a policy warning for richer syntax.

## Dependencies

- Built-in CMake commands and state:
  `get_property()`, `set_property()`, `cmake_parse_arguments()`, `message()`, `file()`, `list()`, and `cmake_language(EVAL CODE ...)`.
- Policy interaction:
  `CMP0183` controls whether full `if()` condition syntax is supported in `add_feature_info()`.
- Implicit integration with `find_package()`:
  the module expects package-related global properties such as `_QUIET` and `_REQUIRED_VERSION` to exist when package discovery has happened elsewhere.

## Integration Points

- Projects typically include this module after or alongside multiple `find_package()` calls and then enrich discovered packages with `set_package_properties()`.
- Finder modules or project code can feed package descriptions and URLs into the `_CMAKE_<pkg>_*` global properties consumed here.
- Feature toggles from project options can be surfaced through `add_feature_info()`, letting the final summary mix package availability with project capability state.
- CI or packaging flows can use `feature_summary(FILENAME ...)` or `feature_summary(VAR ...)` to capture a reproducible configure summary without scraping terminal output.

## Risks

- The module is heavily dependent on global properties, so naming collisions or unexpected external writes can affect summaries across directory scopes.
- `FeatureSummary_DEFAULT_PKG_TYPE` must remain a member of `FeatureSummary_PKG_TYPES`; otherwise the module intentionally halts with a fatal error.
- Quiet packages are filtered unless explicitly included, which can make discovery behavior look inconsistent if callers forget that `find_package(... QUIET)` suppresses summary visibility.
- `set_package_properties()` only promotes package type priority. A later attempt to downgrade a package classification is silently ignored, which can hide caller intent.
- `add_feature_info()` uses evaluated condition strings under `CMP0183 NEW`; malformed or unexpectedly complex expressions can change enablement behavior compared with older CMake policy modes.

## Test/Build Signals

- There is no compile or link output from this module; its main signals are configure-time text, file output, variable output, warnings, deprecations, and fatal errors.
- Positive signal:
  non-empty status sections or written report files confirm that global property aggregation worked.
- Negative signal:
  fatal errors occur for missing `WHAT`, invalid `WHAT` values, invalid package types, or required-package failures when fatal mode is enabled.
- Policy-related signal:
  legacy-style condition handling in `add_feature_info()` can emit `CMP0183` warnings when callers use richer condition syntax without setting policy behavior explicitly.
