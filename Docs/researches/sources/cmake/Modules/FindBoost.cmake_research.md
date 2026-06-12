# Research: sources/cmake/Modules/FindBoost.cmake

## Purpose
`FindBoost.cmake` is CMake’s legacy Boost discovery module. It supports two distinct modes: prefer an upstream `BoostConfig.cmake` package when available, or fall back to manual module-mode discovery of Boost headers, component libraries, dependency relationships, and imported targets. It also preserves a large compatibility surface of legacy variables used by older build scripts.

## Important APIs/data structures
- Policy gate: `CMP0167` disables the module entirely when set to `NEW`.
- Front-end compatibility helpers:
  - `_boost_get_existing_target`
  - `_boost_get_canonical_target_name`
  - `_boost_set_legacy_variables_from_config`
- Search-state/change-tracking helpers:
  - `_Boost_CHANGE_DETECT`
  - `_Boost_FIND_LIBRARY`
  - `_Boost_GUESS_COMPILER_PREFIX`
  - `_Boost_UPDATE_WINDOWS_LIBRARY_SEARCH_DIRS_WITH_PREBUILT_PATHS`
- Dependency knowledge base:
  - `_Boost_COMPONENT_DEPENDENCIES`
  - `_Boost_COMPONENT_HEADERS`
  - `_Boost_MISSING_DEPENDENCIES`
  - `_Boost_COMPILER_FEATURES`
- Core outputs:
  - `Boost_FOUND`, `Boost_INCLUDE_DIRS`, `Boost_LIBRARY_DIRS`, `Boost_LIBRARIES`
  - `Boost_<COMPONENT>_FOUND`, `Boost_<COMPONENT>_LIBRARY[_DEBUG|_RELEASE]`
  - imported targets `Boost::headers`, `Boost::boost`, and `Boost::<component>`
- The file stores persistent cache/internal state such as `_Boost_COMPONENTS_SEARCHED` and `_..._LAST` values to detect reconfiguration-causing input changes.

## Control flow
1. Fail early when `CMP0167` removes the module; exit early for the module test harness.
2. Try config-mode `find_package(Boost NO_MODULE)` unless `Boost_NO_BOOST_CMAKE` is set.
   - If config mode succeeds, normalize component result variables, run `find_package_handle_standard_args`, backfill legacy variables/targets, and return.
3. In module mode, initialize defaults for debug/release/static/runtime selection and compute the list of acceptable Boost versions.
4. Collect search hints from CMake variables and environment variables, then detect whether relevant inputs changed since the previous run.
5. Find `Boost_INCLUDE_DIR`, parse `boost/version.hpp`, and compute `Boost_VERSION*` values.
6. Derive naming conventions for libraries:
   - namespace prefix,
   - compiler suffix,
   - threading tag,
   - ABI tags,
   - optional architecture tag.
7. Build library search paths for release and debug configurations, including Windows prebuilt-layout heuristics.
8. Expand requested components by following transitive dependency rules from `_Boost_COMPONENT_DEPENDENCIES`; resolve `Threads` if `thread` is involved.
9. For each component:
   - identify a representative header and check its existence,
   - generate candidate release/debug library names under multiple naming conventions,
   - search libraries,
   - collapse debug/release findings into `Boost_<COMPONENT>_LIBRARY`,
   - capture component-specific compiler feature requirements.
10. Run `find_package_handle_standard_args(Boost ... HANDLE_COMPONENTS)`.
11. If found, create imported targets with per-config imported locations, include directories, transitive dependencies, and interface compile features.
12. Rebuild `Boost_LIBRARIES`, mark cache entries advanced, and persist the “last used” inputs for future change detection.

## Dependencies
- `FindPackageHandleStandardArgs`.
- `find_package(Threads)` when `thread` is requested.
- CMake cache and environment variables such as `BOOST_ROOT`, `BOOST_INCLUDEDIR`, `BOOST_LIBRARYDIR`, and `Boost_*` control flags.
- Hardcoded internal metadata for Boost versions, component dependencies, header sentinels, and compiler-tag naming schemes.

## Integration points
- Primary consumer entry point is `find_package(Boost ...)`.
- Bridges old variable-based consumption with modern target-based linking.
- Interacts with policy `CMP0074` for `Boost_ROOT`, `CMP0093` for version formatting, and internal policies `CMP0102`/`CMP0159` while the module executes.
- Integrates with upstream BoostConfig packages when present, but still maps their outputs back into legacy variables for compatibility.

## Risks
- The module is large and heavily heuristic. Compiler suffix detection, ABI tag construction, and platform-specific path guesses can drift from real Boost packaging conventions.
- Component dependency data is manually maintained by Boost version range; new Boost releases can produce incorrect imported targets or incomplete transitive link closure.
- Imported targets created on the first successful call are intentionally sticky, so subsequent `find_package(Boost)` calls with different linkage options in the same directory tree may not behave as callers expect.
- The module mixes configure-time state caching with change detection. Incorrect cache persistence can keep stale include/library locations alive until a tracked variable changes.
- Header-based sanity checks can fail for repackaged or stripped installations even when a library exists.

## Test/build signals
- `find_package_handle_standard_args` is the final configure-time success/failure gate.
- `Boost_DEBUG` emits rich trace output for search inputs, computed suffixes, candidate names, and paths.
- Warnings surface version drift (`Boost_NO_WARN_NEW_VERSIONS`), missing imported targets from config packages, and components lacking header sentinels.
- Imported targets encode the best build-time signal: if target creation succeeds with correct transitive `INTERFACE_LINK_LIBRARIES`, downstream builds generally get a coherent Boost link model.
