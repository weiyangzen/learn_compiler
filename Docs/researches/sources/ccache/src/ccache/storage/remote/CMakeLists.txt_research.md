# Research: sources/ccache/src/ccache/storage/remote/CMakeLists.txt

## Purpose
Defines which remote-storage source files are compiled into the `ccache_framework` target and gates optional backends behind CMake feature flags.

## Important APIs/data structures
The relevant build variables are `sources`, `REDIS_STORAGE_BACKEND`, and `HTTP_STORAGE_BACKEND`. The script also glob-loads all `*.hpp` headers into the target source list.

## Control flow
The file always includes `client.cpp`, `filestorage.cpp`, `helper.cpp`, and `remotestorage.cpp`. It conditionally appends `redisstorage.cpp` and `httpstorage.cpp` depending on configured backend support, then exports the resulting list with `target_sources`.

## Dependencies
Depends on the surrounding CMake configuration having already defined `ccache_framework` and the backend option variables.

## Integration points
This build script is the switch that makes the builtin remote backends available to `storage.cpp`. If a backend is disabled here, the corresponding include and feature entry are omitted at compile time.

## Risks
Using `file(GLOB headers *.hpp)` can mask accidental header additions or removals in code review because the build list updates implicitly. Backend macro and source-list mismatches would surface as link or include errors.

## Test/build signals
The conditional source inclusion matches the `#ifdef HAVE_HTTP_STORAGE_BACKEND` and `#ifdef HAVE_REDIS_STORAGE_BACKEND` usage in C++, so successful builds validate that the CMake and preprocessor feature models stay aligned.
