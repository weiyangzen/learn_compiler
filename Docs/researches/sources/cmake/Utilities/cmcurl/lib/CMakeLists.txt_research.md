# Research: sources/cmake/Utilities/cmcurl/lib/CMakeLists.txt

## Purpose
This CMake file is the `cmcurl` library entry point for CMake-based builds. Its active path configures generated headers, imports source lists from `Makefile.inc`, creates the `cmcurl` target, and links platform or TLS dependencies needed when CMake embeds curl inside CMake.

## Important APIs/Data Structures
- `curl_transform_makefile_inc(...)` converts `Makefile.inc` into CMake-readable variables such as `CSOURCES` and `HHEADERS`.
- `configure_file(...)` produces `curl_config.h` in the build tree.
- `add_library(cmcurl ${HHEADERS} ${CSOURCES})` is the main target definition in the CMake-specific path.
- `target_compile_definitions`, `target_link_libraries`, and `target_precompile_headers` attach compile flags, dependency libraries, and optional PCH settings.

## Control Flow
The file first sets output naming and compile definitions, then generates `curl_config.h`, transforms and includes `Makefile.inc`, and appends the generated header to `HHEADERS`. After include-directory setup, the CMake-specific section creates `cmcurl`, links `${CURL_LIBS}`, optionally enables PCH on Windows, and optionally copies OpenSSL DLLs for test/runtime support. A `return()` ends execution early, so the upstream libcurl static/shared target logic below is intentionally skipped in CMake's vendored build.

## Dependencies
- Build-time dependency on `Makefile.inc` for authoritative source/header lists.
- CMake variables such as `${CURL_LIBS}`, `${CURL_DEBUG_MACROS}`, `${LIB_NAME}`, `${PROJECT_SOURCE_DIR}`, and `${PROJECT_BINARY_DIR}` must already be defined by higher-level CMake code.
- Optional OpenSSL and Windows logic depends on `CURL_USE_OPENSSL`, `OPENSSL_FOUND`, and DLL discovery helpers.

## Integration Points
- Integrates vendored curl sources into CMake as target `cmcurl`.
- Exposes `CURL_STATICLIB` as an interface compile definition to downstream users.
- Produces a generated `curl_config.h` consumed by curl sources during compilation.
- Hooks into CMake test/runtime behavior by copying OpenSSL DLLs into the build tree on Windows.

## Risks
- The early `return()` means upstream libcurl target logic is dead in this build mode; maintainers must keep the CMake-specific block fully sufficient.
- Build correctness depends on `Makefile.inc` transformation staying aligned with upstream curl source lists.
- Windows DLL copy logic is legacy-name specific (`libeay32.dll`, `ssleay32.dll`) and may not match modern OpenSSL packaging.

## Test/Build Signals
- `set_property(... COMPILE_DEFINITIONS ... "BUILDING_LIBCURL")` indicates the library is compiled as curl internals, not as external headers only.
- Optional PCH and OpenSSL copy commands are build-graph signals that this file is expected to support Windows CI/runtime scenarios.
- Because `cmcurl` is built directly from `${CSOURCES}`/`${HHEADERS}`, any mismatch in generated lists will fail at configure or compile time.
