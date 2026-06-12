# Research: sources/cmake/Modules/FetchContent.cmake

## Purpose

`FetchContent.cmake` provides configure-time dependency population for content described with `ExternalProject`-style download arguments. Its job is to record dependency details once, make them available deterministically across nested projects, optionally satisfy them via `find_package()` or a dependency provider, and finally expose fetched source trees to the current configure run, including `add_subdirectory()` integration when the populated content is a CMake project.

## Important APIs/Data Structures

- Public commands:
  `FetchContent_Declare()`, `FetchContent_MakeAvailable()`, `FetchContent_Populate()`, `FetchContent_GetProperties()`, and `FetchContent_SetPopulated()`.
- Internal storage is global-property based and keyed by lowercase content names.
  Important properties include `_FetchContent_<name>_savedDetails`, `_find_package_args`, `_override_find_package`, `_direct_population`, `_sourceDir`, `_binaryDir`, and `_populated`.
- `FetchContent_Declare()` records normalized content arguments and derives default `SOURCE_DIR` / `BINARY_DIR` under `FETCHCONTENT_BASE_DIR`.
- `FetchContent_GetProperties()` and `FetchContent_SetPopulated()` are the query/update interface for whether content has already been handled and where its source/build directories live.
- `FetchContent_MakeAvailable()` is implemented as a macro so that `*_SOURCE_DIR`, `*_BINARY_DIR`, and `*_POPULATED` variables remain visible to the caller.
- Population backends are split between:
  `__FetchContent_populateSubbuild()` for the historical ExternalProject sub-build path,
  and `__FetchContent_populateDirect()` for newer direct-step execution under `CMP0168 NEW`.
- Find-package redirection is materialized through files in `CMAKE_FIND_PACKAGE_REDIRECTS_DIR`, using templates under the module’s `FetchContent/` helper directory.

## Control Flow

- `FetchContent_Declare()` first validates incompatible options such as `OVERRIDE_FIND_PACKAGE` plus `FIND_PACKAGE_ARGS`.
- It then normalizes selected arguments:
  fills in default source/build directories,
  resolves relative git remotes through `_ep_resolve_git_remote()`,
  hashes SVN repository URLs into source directories to avoid stale checkout reuse,
  and injects `DOWNLOAD_EXTRACT_TIMESTAMP` behavior based on `CMP0135`.
- The declare step stores the first declaration only.
  `__FetchContent_declareDetails()` exits early if `_savedDetails` already exists, enforcing “first declaration wins” across project hierarchies.
- During `FetchContent_MakeAvailable()` for each dependency:
  it temporarily disables header-set verification variables,
  skips provider/find-package paths if `FETCHCONTENT_SOURCE_DIR_<NAME>` is set,
  gives a dependency provider first chance if one is registered,
  optionally retries `find_package()` using stored `FIND_PACKAGE_ARGS`,
  and falls back to internal population if the dependency is still unresolved.
- `__FetchContent_Populate()` handles two modes:
  direct population from full details passed on the call,
  or population from previously declared details keyed by content name.
- Saved-detail population supports three major branches:
  manual source override with `FETCHCONTENT_SOURCE_DIR_<NAME>`,
  disconnected reuse via `FETCHCONTENT_FULLY_DISCONNECTED`,
  or active download/update/patch execution via `__FetchContent_doPopulation()`.
- `__FetchContent_doPopulation()` parses common arguments, canonicalizes absolute paths, exports source/build dirs to the caller, and dispatches to direct or sub-build execution.
- `__FetchContent_populateDirect()` generates download/update/patch scripts with shared `ExternalProject` internals, tracks them with local stamp files, and only reruns steps whose inputs changed.
- After successful population, `FetchContent_SetPopulated()` records global state, `__FetchContent_setupFindPackageRedirection()` writes redirect config files when needed, and `FetchContent_MakeAvailable()` conditionally calls `add_subdirectory()` if the populated source tree contains `CMakeLists.txt` or a declared `SOURCE_SUBDIR/CMakeLists.txt`.

## Dependencies

- Internal CMake helper code:
  `ExternalProject/shared_internal_commands.cmake` and several `_ep_*` helper functions from the ExternalProject implementation.
- Built-in CMake facilities:
  `cmake_parse_arguments()`, `cmake_language(EVAL CODE ...)`, `configure_file()`, `add_subdirectory()`, `find_package()`, `file()`, `message()`, `block(SCOPE_FOR POLICIES)`, and global properties.
- Template files under the module helper directory:
  `FetchContent/package-config.cmake.in` and `FetchContent/package-config-version.cmake.in`.
- Policies shape behavior materially:
  `CMP0135`, `CMP0150`, `CMP0168`, `CMP0169`, and `CMP0170`.
- External execution dependencies are indirect:
  actual download/update/patch behavior is delegated to `ExternalProject` machinery and whatever tools are required by the chosen transport, VCS, archive format, or patch command.

## Integration Points

- Parent/child CMake project hierarchies share declared dependency metadata through global properties, which is how top-level projects override nested `FetchContent_Declare()` calls.
- Dependency providers can intercept `FETCHCONTENT_MAKEAVAILABLE_SERIAL` requests and must call `FetchContent_SetPopulated()` if they satisfy them.
- `find_package()` integration works in two ways:
  pre-population probing through stored `FIND_PACKAGE_ARGS`,
  and post-population redirection through generated config files in `CMAKE_FIND_PACKAGE_REDIRECTS_DIR`.
- Consumers of populated CMake projects integrate through automatic `add_subdirectory()` and can also rely on exported `*_SOURCE_DIR` / `*_BINARY_DIR` variables.
- Manual developer overrides integrate through cache variables such as `FETCHCONTENT_SOURCE_DIR_<NAME>`, `FETCHCONTENT_UPDATES_DISCONNECTED_<NAME>`, and `FETCHCONTENT_BASE_DIR`.

## Risks

- Behavior changes significantly with policy state, especially `CMP0168`, `CMP0169`, and `CMP0170`, so the same project can populate dependencies differently across CMake policy modes.
- Relative manual source overrides are only warned about, not rejected, which leaves behavior dependent on caller directory scope.
- “First declaration wins” is intentional, but it can surprise nested projects when a parent or sibling has already recorded different details.
- `FETCHCONTENT_FULLY_DISCONNECTED` is unsafe on a first configure unless sources already exist; the module warns or errors depending on `CMP0170`.
- The module relies on global properties and generated redirect files, so stale or conflicting state can be difficult to reason about when multiple dependencies or providers are involved.
- `FetchContent_MakeAvailable()` temporarily mutates verification variables and `CMAKE_EXPORT_FIND_PACKAGE_NAME`; it restores them, but nested flows make this a sensitive area for regressions.

## Test/Build Signals

- Configure-time success signals include populated `*_SOURCE_DIR` / `*_BINARY_DIR` variables, recorded `_POPULATED` state, generated redirect config files, and downstream `add_subdirectory()` execution.
- Failure signals include fatal errors for missing declarations, bad option combinations, empty content names, repeated deprecated `FetchContent_Populate(<name>)` calls in one run, missing manual source directories, and unsupported variable values such as invalid `FETCHCONTENT_TRY_FIND_PACKAGE_MODE`.
- Warning/deprecation signals cover:
  deprecated one-argument `FetchContent_Populate(<name>)`,
  unsafe relative source overrides,
  unset `CMP0135` behavior for URL extraction timestamps,
  and disconnected mode on unpopulated trees.
- Build-tool sensitivity remains visible when the sub-build path is used, because the sub-build strategy depends on normal `ExternalProject` execution infrastructure.
