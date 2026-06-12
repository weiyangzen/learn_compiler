# Research: sources/cmake/Modules/FindPostgreSQL.cmake

## Purpose
`FindPostgreSQL.cmake` finds the PostgreSQL client library (`libpq`), headers, optional server headers, and derives a version string from PostgreSQL configuration headers. It exports an imported target `PostgreSQL::PostgreSQL`.

## Important APIs/data structures
- Public entrypoint: `find_package(PostgreSQL [<version>] [COMPONENTS Server])`.
- Result variables: `PostgreSQL_FOUND`, `PostgreSQL_VERSION`, `PostgreSQL_LIBRARIES`, `PostgreSQL_INCLUDE_DIRS`, `PostgreSQL_LIBRARY_DIRS`, `PostgreSQL_TYPE_INCLUDE_DIR`.
- Component variable: `PostgreSQL_Server_FOUND`.
- Cache/input variables: `PostgreSQL_INCLUDE_DIR`, `PostgreSQL_LIBRARY`, `PostgreSQL_ROOT`, `PostgreSQL_ADDITIONAL_VERSIONS`.
- Imported target: `PostgreSQL::PostgreSQL`.
- Internal helpers:
  - `__postgresql_find_library(...)`
  - `__postgresql_import_library(...)`.

## Control flow
The module builds a prioritized list of known PostgreSQL versions, optionally prefixed by `PostgreSQL_ADDITIONAL_VERSIONS`, and derives platform-specific suffix lists for include, server-include, and library locations. It then resolves `libpq-fe.h` and `catalog/pg_type.h` with `find_path()`.

Library discovery either honors a pre-set `PostgreSQL_LIBRARY` or performs a release/debug search via `__postgresql_find_library()` followed by `SelectLibraryConfigurations.cmake`. Version extraction comes from scanning one of the discovered `pg_config*.h` headers for `PG_VERSION_NUM`; if not present, it falls back to parsing `PG_VERSION`. The module understands both pre-10 version encoding (`major.minor.patch`) and post-10 encoding (`major.minor`).

If the `Server` component is requested, it explicitly requires `PostgreSQL_TYPE_INCLUDE_DIR`. `find_package_handle_standard_args()` then validates the client library, main include dir, optional component, and requested version. On success it builds `PostgreSQL_INCLUDE_DIRS` by appending the server include dir when available and creates `PostgreSQL::PostgreSQL` with config-specific imported locations.

## Dependencies
- `SelectLibraryConfigurations.cmake`.
- `FindPackageHandleStandardArgs.cmake`.
- Platform conventions around PostgreSQL install directory layouts.

## Integration points
- Consumers can request `COMPONENTS Server` when extension/server module builds need internal server headers.
- The imported target carries include directories but does not add transitive dependencies beyond `libpq` itself.
- `PostgreSQL_ADDITIONAL_VERSIONS` allows projects to bias discovery toward custom installations.

## Risks
- Search heuristics rely on a finite list of known versioned directory names and may need maintenance for new packaging schemes.
- Version parsing depends on `pg_config*.h` presence and macro layout.
- The server component is header-only from this module's perspective; it does not validate server libraries or binaries.

## Test/build signals
- Discovery of `libpq-fe.h` and `pq/libpq` is the core client signal.
- Presence of `catalog/pg_type.h` is the server-header signal.
- `pg_config*.h` parsing provides version/build metadata.
- Imported target creation with include dirs and release/debug library locations indicates complete integration readiness.
