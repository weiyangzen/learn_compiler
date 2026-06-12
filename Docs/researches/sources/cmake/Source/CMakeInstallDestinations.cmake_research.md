# Research: sources/cmake/Source/CMakeInstallDestinations.cmake

## Purpose
Computes the canonical install-directory layout for CMake’s own binaries, data, docs, info pages, man pages, and XDG data across platform families, while exposing cache overrides.

## Important APIs/Data Structures
- Platform-specific defaults: `CMAKE_BIN_DIR_DEFAULT`, `CMAKE_DATA_DIR_DEFAULT`, `CMAKE_DOC_DIR_DEFAULT`, `CMAKE_INFO_DIR_DEFAULT`, `CMAKE_MAN_DIR_DEFAULT`, `CMAKE_XDGDATA_DIR_DEFAULT`.
- Cache override `CMake_INSTALL_INFIX`.
- Per-kind cache entries `CMAKE_<KIND>_DIR`.
- Final computed variables `CMake_INSTALL_<KIND>_DIR`.
- Apple app-bundle helper variables `CMake_INSTALL_APP_DIR` and `CMake_INSTALL_APP_DIR_SLASH`.

## Control Flow
- Chooses default directory layouts for BeOS/Haiku, Cygwin, or all other platforms.
- Defines human-readable descriptions for each install kind.
- Initializes `CMake_INSTALL_INFIX` as an advanced cache entry.
- For Apple Qt dialog app bundles, switches the base path to `CMake.app/Contents`; otherwise uses the prefix root.
- Iterates install kinds (`BIN`, `DATA`, `DOC`, `INFO`, `MAN`, `XDGDATA`):
  - seeds empty cache entries so user overrides are detectable,
  - assigns defaults when unset,
  - strips leading `/` to force relative-to-prefix behavior,
  - composes the final installation path under the app-bundle root if needed.

## Dependencies
- Uses version variables such as `CMake_VERSION_MAJOR`, `CMake_VERSION_MINOR`, and full `CMake_VERSION`.
- Depends on `BUILD_QtDialog` when computing Apple app-bundle layout.

## Integration Points
- Included by top-level CMake build logic to standardize installation destinations used by `install()` commands elsewhere.

## Risks
- Comments note bootstrap formatting expectations, so seemingly harmless formatting changes can break bootstrap parsers.
- Full-version vs major/minor-version directory naming differs by platform branch, which can surprise packagers.
- User cache overrides are normalized by stripping leading `/`, so absolute-path intent is intentionally discarded.

## Test/Build Signals
- Successful configuration populates install-path cache variables; there are no direct build actions.
