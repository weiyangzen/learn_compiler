# Research: sources/cmake/Modules/FindSQLite3.cmake

## Purpose
`FindSQLite3.cmake` locates the SQLite 3 library, optionally uses `pkg-config` as a hint source, extracts the version from `sqlite3.h`, and creates imported targets for modern target-based linking.

## Important APIs/data structures
- Policy `CMP0159` is enabled to make `file(STRINGS ... REGEX ...)` match handling predictable.
- `PC_SQLite3_*` values from `pkg_check_modules` act as discovery hints rather than authoritative outputs.
- Main results are `SQLite3_INCLUDE_DIR`, `SQLite3_LIBRARY`, `SQLite3_VERSION`, `SQLite3_INCLUDE_DIRS`, and `SQLite3_LIBRARIES`.
- Imported targets `SQLite3::SQLite3` and deprecated alias-style target `SQLite::SQLite3` are created when found.

## Control flow
The module first calls `find_package(PkgConfig QUIET)` and, if available, `pkg_check_modules(PC_SQLite3 QUIET sqlite3)`. It then searches for `sqlite3.h` and `sqlite3`/`sqlite` libraries using the pkg-config include/library directories as hints. If the header is found, it extracts `SQLITE_VERSION` with `file(STRINGS)` and regex matching. `find_package_handle_standard_args` finalizes discovery, after which the module populates include/library aggregate variables and creates imported targets with include directories and library locations attached.

## Dependencies
- Uses `PkgConfig` optionally, `find_path`, `find_library`, `file(STRINGS)`, and `FindPackageHandleStandardArgs`.
- No compile tests are performed.

## Integration points
- Preferred downstream surface is `target_link_libraries(... SQLite3::SQLite3)`.
- A deprecated `SQLite::SQLite3` target is also created for compatibility, with a deprecation message stored on the target.
- The module is straightforward to consume from both variable-based and target-based code.

## Risks
- Version detection trusts the header and does not verify that the selected library binary matches it.
- `pkg-config` only supplies hints; if it points to a different installation than normal filesystem search picks, header/library mismatches are possible.
- The deprecated target name may encourage mixed conventions in downstream code.

## Test/build signals
- Successful header/library discovery plus version-header parsing are the primary signals.
- Imported target creation indicates the module found enough coherent information for modern CMake linking.
- No link or compile validation is attempted.
