# Research: sources/cmake/Modules/FindOpenSSL.cmake

## Purpose
`FindOpenSSL.cmake` locates OpenSSL headers plus the `crypto` and optionally `ssl` libraries, determines the installed version, models static-library dependency closure, and exposes imported targets `OpenSSL::Crypto`, `OpenSSL::SSL`, and `OpenSSL::applink`.

## Important APIs/data structures
- Public entrypoint: `find_package(OpenSSL [<version>] [COMPONENTS Crypto SSL])`.
- Result variables: `OpenSSL_FOUND`, `OpenSSL_VERSION`, `OPENSSL_INCLUDE_DIR`, `OPENSSL_CRYPTO_LIBRARY`, `OPENSSL_SSL_LIBRARY`, `OPENSSL_CRYPTO_LIBRARIES`, `OPENSSL_SSL_LIBRARIES`, `OPENSSL_LIBRARIES`, `OPENSSL_APPLINK_SOURCE`.
- Hints/inputs: `OPENSSL_ROOT_DIR`, `OPENSSL_USE_STATIC_LIBS`, `OPENSSL_MSVC_STATIC_RT`.
- Imported targets: `OpenSSL::Crypto`, `OpenSSL::SSL`, `OpenSSL::applink`.
- Internal helpers:
  - `_OpenSSL_test_and_find_dependencies(...)`
  - `_OpenSSL_add_dependencies(...)`
  - `_OpenSSL_target_add_dependencies(target)`.

## Control flow
The module optionally consults `pkg-config` on UNIX to seed include/lib hints. If static linking is requested, it temporarily rewrites `CMAKE_FIND_LIBRARY_SUFFIXES` to prefer archives. It then builds a platform-specific search strategy:
- On Windows/MSVC it computes naming permutations based on architecture, runtime mode (`MD`/`MT`), static-vs-shared preference, and debug/release suffixing.
- On MinGW and generic Windows it searches narrower name sets.
- On non-Windows it looks for `ssl` and `crypto` under standard suffixes and pkg-config-provided directories.

After locating the libraries, the module computes derived library lists and, for static libraries on UNIX, augments them with transitive dependencies such as `ZLIB`, `Threads`, `dl`, and extra pkg-config-reported libs. It parses `openssl/opensslv.h` to derive the version, supporting both the old `OPENSSL_VERSION_NUMBER` encoding and the OpenSSL 3 `OPENSSL_VERSION_STR` form.

Component handling marks `OpenSSL_Crypto_FOUND` and `OpenSSL_SSL_FOUND` separately, then `find_package_handle_standard_args()` validates required inputs, component requests, and version ranges. If found, the module emits imported targets with configuration-specific locations and dependency properties. For MSVC and sufficiently new OpenSSL, it additionally exposes `OpenSSL::applink` through `INTERFACE_SOURCES`.

## Dependencies
- `FindPkgConfig.cmake` on UNIX for `openssl.pc`.
- `FindZLIB.cmake` and `FindThreads.cmake` when static dependency discovery needs them.
- `SelectLibraryConfigurations.cmake`.
- `FindPackageHandleStandardArgs.cmake`.
- CMake built-ins for registry lookup, file parsing, and imported target construction.

## Integration points
- Typical consumer path is `find_package(OpenSSL COMPONENTS SSL)` then link `OpenSSL::SSL`.
- `OpenSSL::SSL` links `OpenSSL::Crypto` automatically.
- `OpenSSL::applink` is meant to be linked `PRIVATE` on MSVC builds needing BIO/runtime glue.
- Projects can override root, static preference, and MSVC CRT assumptions through the documented hint variables.

## Risks
- Windows search logic is extensive but brittle because it depends on historical naming conventions and installer layouts.
- Static dependency inference relies on `pkg-config` completeness or Linux defaults; missing `.pc` metadata can under-report needed link deps.
- Version extraction assumes canonical `opensslv.h` macro formats.
- The temporary rewrite of `CMAKE_FIND_LIBRARY_SUFFIXES` is restored at the end, but early user-side interference could complicate reasoning.

## Test/build signals
- Successful `find_path` and `find_library` calls for headers and `crypto` are mandatory success signals.
- Optional `pkg-config --version`/module output influences static dependency signals.
- `opensslv.h` parsing provides version signals used by `find_package_handle_standard_args`.
- Imported targets receiving `IMPORTED_LOCATION[_DEBUG|_RELEASE]` and dependency properties indicate a complete build integration result.
