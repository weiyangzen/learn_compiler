# Research: sources/cmake/Modules/FindPkgConfig.cmake

## Purpose
`FindPkgConfig.cmake` wraps the external `pkg-config` tool, exposing CMake commands to query `.pc` metadata, populate structured result variables, and create imported targets from pkg-config modules.

## Important APIs/data structures
- Public entrypoint: `find_package(PkgConfig [<version>])`.
- Result variables: `PkgConfig_FOUND`, `PkgConfig_VERSION`, `PKG_CONFIG_EXECUTABLE`, `PKG_CONFIG_ARGN`.
- Public commands:
  - `pkg_check_modules(...)`
  - `pkg_search_module(...)`
  - `pkg_get_variable(...)`
- Imported target pattern: `PkgConfig::<prefix>` when `IMPORTED_TARGET` is requested.
- Key internal helpers:
  - `_pkgconfig_invoke`, `_pkgconfig_invoke_dyn`
  - `_pkgconfig_parse_options`
  - `_pkg_find_libs`
  - `_pkg_create_imp_target`
  - `_pkg_set_path_internal`, `_pkg_restore_path_internal`
  - `_pkg_check_modules_internal`
  - extraction helpers for Apple frameworks and `-isystem`.

## Control flow
The module first initializes `PKG_CONFIG_EXECUTABLE` and optional `PKG_CONFIG_ARGN` from the `PKG_CONFIG` environment variable if not already cached. It then finds an executable among `pkg-config`, `pkg-config.bat`, and `pkgconf`, with a Windows validator that rejects Strawberry Perl's pure-Perl implementation. It executes `pkg-config --version`; failure here clears the executable and stores a detailed reason message for `find_package_handle_standard_args()`.

The helper macros then implement the actual query layer. `_pkg_set_path_internal` temporarily augments `PKG_CONFIG_PATH` from `CMAKE_PREFIX_PATH`, framework paths, and app bundle paths unless disabled, and forces `PKG_CONFIG_ALLOW_SYSTEM_LIBS/CFLAGS=1` so pkg-config doesn't strip system directories. `_pkgconfig_invoke` shells out to pkg-config, normalizes whitespace/quoting, optionally regex-cleans prefixes like `-I`/`-L`/`-l`, and caches results. `_pkg_find_libs` maps `-lfoo` plus `-L` hints to absolute libraries when possible.

`pkg_check_modules()` validates all requested modules, records per-module version/prefix/include/libdir metadata, collects combined cflags/ldflags/static variants, optionally normalizes frameworks and `-isystem`, and can emit `PkgConfig::<prefix>`. `pkg_search_module()` iterates possible alternatives and stops at the first success. `pkg_get_variable()` reads a single pkg-config variable, optionally redefining `.pc` variables with `--define-variable=...`.

## Dependencies
- `FindPackageHandleStandardArgs.cmake`.
- External `pkg-config`/`pkgconf` executable.
- CMake environment variables and global properties related to library search architecture.

## Integration points
- Many other find modules use `find_package(PkgConfig QUIET)` or `pkg_check_modules()` for hinting or full discovery.
- Imported targets generated here can substitute for handwritten `Find*.cmake` logic when upstream packages ship reliable `.pc` files.
- The module interacts with user-provided `PKG_CONFIG_PATH`, `PKG_CONFIG_EXECUTABLE`, `PKG_CONFIG_ARGN`, and `PKG_CONFIG_USE_CMAKE_PREFIX_PATH`.

## Risks
- Behavior depends on the external pkg-config implementation and version; the module contains compatibility code for quoting and version quirks.
- Environment mutation around `PKG_CONFIG_PATH` and `PKG_CONFIG_ALLOW_SYSTEM_*` is temporary but global during command execution.
- Cached results are keyed by prefix and pkg-config version; stale results are possible if package arguments or environment change unexpectedly.
- Absolute library resolution can fail for linker-visible but filesystem-obscure libs, in which case names are passed through raw.

## Test/build signals
- `pkg-config --version` is the foundational tool-availability signal.
- Successful `--exists`/constraint checks inside `_pkg_check_modules_internal` are the module-availability signals.
- Combined outputs like `<prefix>_LIBRARIES`, `<prefix>_INCLUDE_DIRS`, `<prefix>_LDFLAGS_OTHER`, and static variants are the main build-use signals.
- Creation of `PkgConfig::<prefix>` indicates full translation from pkg-config metadata into CMake target properties.
