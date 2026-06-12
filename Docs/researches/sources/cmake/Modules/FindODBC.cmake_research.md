# Research: sources/cmake/Modules/FindODBC.cmake

## Purpose

`FindODBC.cmake` locates an ODBC implementation and exposes a normalized include path, library list, and imported target. It supports Windows SDK-backed ODBC and Unix-like environments using either `unixODBC` or `iODBC`.

## Important APIs/data structures

- Public entry point: `find_package(ODBC)`.
- Imported target: `ODBC::ODBC`.
- Main result/cache variables:
  - `ODBC_FOUND`
  - `ODBC_INCLUDE_DIRS`, `ODBC_LIBRARIES`
  - `ODBC_INCLUDE_DIR`, `ODBC_LIBRARY`, `ODBC_CONFIG`
- Internal accumulators:
  - `_odbc_include_paths`
  - `_odbc_lib_paths`
  - `_odbc_lib_names`
  - `_odbc_required_libs_names`
  - `_odbc_required_libs_paths`

## Control flow

1. Initialize internal lists for discovered include/library hints and required side libraries.
2. On Windows, assume the SDK provides ODBC and seed library names such as `odbc32.lib` plus extra libraries like `odbccp32` and `ws2_32`.
3. On Unix, look for `odbc_config` or `iodbc-config`.
4. If a config tool exists, run `--cflags` and `--libs`, parse `-I`, `-L`, and `-l` options, and separate the main ODBC library from auxiliary dependencies.
5. If no config tool exists on Unix, fall back to searching common ODBC library names directly.
6. Find `sql.h` and the main library.
7. Resolve auxiliary required libraries if needed.
8. Finalize with `find_package_handle_standard_args`, assemble `ODBC_INCLUDE_DIRS` and `ODBC_LIBRARIES`, and create `ODBC::ODBC` as either an `UNKNOWN IMPORTED` target or an `INTERFACE IMPORTED` target depending on whether the main library is an absolute path.

## Dependencies

- Includes `FindPackageHandleStandardArgs`.
- Uses `execute_process` to interrogate Unix config tools.
- Depends on host platform conventions for Windows SDK libraries or Unix config utilities.

## Integration points

- Downstream projects consume `ODBC::ODBC` or the raw include/library variables.
- The module is designed to work with user hints like `ODBC_ROOT`, `CMAKE_PREFIX_PATH`, `ODBC_CONFIG`, `ODBC_LIBRARY`, and `ODBC_INCLUDE_DIR`.
- Runtime driver selection is intentionally out of scope; this only locates the API layer.

## Risks

- On Unix, the module cannot express a preference between `unixODBC` and `iODBC` unless the caller pins `ODBC_CONFIG`.
- The config-tool parsing assumes conventional `-I/-L/-l` output and may miss unusual flags.
- On Windows, the module assumes ODBC is available through the active SDK rather than searching third-party alternatives.
- There is no compile validation, so headers and libraries may still be inconsistent in custom installations.

## Test/build signals

- Success requires `ODBC_LIBRARY`, and on non-Windows also `ODBC_INCLUDE_DIR`.
- Presence of a config tool is a strong discovery signal because it yields explicit include/lib metadata.
- Imported target shape reflects whether the library was found by absolute path or linker name only.
