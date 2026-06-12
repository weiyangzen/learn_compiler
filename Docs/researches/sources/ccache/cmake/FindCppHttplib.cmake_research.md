# Research: sources/ccache/cmake/FindCppHttplib.cmake

## Purpose
This finder resolves the HTTP backend dependency `cpp-httplib`, supporting both full CMake packages and single-header or traditional-library system installations.

## Important APIs/Data Structures
- Search variables: `CPPHTTPLIB_INCLUDE_DIR`, `CPPHTTPLIB_LIBRARY`.
- Targets: `dep_cpphttplib` as either an alias, imported library, or imported interface target.
- Version parsing from `httplib.h` via `CPPHTTPLIB_VERSION`.

## Control Flow
The module first honors `DEP_CPPHTTPLIB=BUNDLED`, then tries `find_package(httplib)`, then falls back to manual header and optional library detection. On success it registers the dependency; otherwise it announces bundled fallback.

## Dependencies
It depends on `register_dependency` and on whichever packaging convention the host distribution uses for cpp-httplib.

## Integration Points
- Enabled only when `HTTP_STORAGE_BACKEND` is on.
- Supplies `dep_cpphttplib` to `ccache_framework` when remote HTTP storage support is compiled.

## Risks
The dependency is packaged inconsistently across distributions, which is why this module is more complex than most. Like `FindBlake3.cmake`, bundled fallback is only signaled here, not fully materialized.

## Test/Build Signals
The configuration log indicates whether the dependency came from a CMake config, a library, or a header-only system install. Successful HTTP-backend linking is the downstream proof.
