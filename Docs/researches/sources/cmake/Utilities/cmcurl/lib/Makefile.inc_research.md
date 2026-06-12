# Research: sources/cmake/Utilities/cmcurl/lib/Makefile.inc

## Purpose
`Makefile.inc` is the shared manifest of curl library sources and headers. It centralizes file membership for build systems so CMake and autotools can derive consistent library contents from one place.

## Important APIs/Data Structures
- Variable groups such as `LIB_CURLX_CFILES`, `LIB_VAUTH_CFILES`, `LIB_VTLS_CFILES`, `LIB_VQUIC_CFILES`, `LIB_VSSH_CFILES`, and `LIB_CFILES` organize sources by subsystem.
- Matching `*_HFILES` variables enumerate internal headers for packaging or IDE/build metadata.
- The file is declarative rather than executable; its "data structure" is the set of make variables containing path lists.

## Control Flow
There is no runtime control flow. Build tooling reads the variable assignments, expands line continuations, and consumes the resulting path lists. In the CMake path, `curl_transform_makefile_inc()` converts this file into a CMake include file, so this manifest directly drives the source set compiled into `cmcurl`.

## Dependencies
- Depends on the physical presence of the listed files under `curlx/`, `vauth/`, `vtls/`, `vquic/`, `vssh/`, and the root `lib/` directory.
- Consumed by both `CMakeLists.txt` and autotools-oriented files referenced in the comment header.

## Integration Points
- Acts as the authoritative source inventory for the vendored curl library build.
- Newly added source files must be registered here to reach the CMake build path shown in `CMakeLists.txt`.
- Group boundaries communicate subsystem layering to maintainers even though they are not compiled separately here.

## Risks
- If this manifest lags behind actual source additions or removals, build systems diverge or silently omit code.
- Because the file is shared across generators, syntax changes must remain compatible with the transformation logic used by CMake.
- Large flat lists increase merge-conflict risk when multiple features add files concurrently.

## Test/Build Signals
- The explicit inclusion of files like `altsvc.c`, `asyn-ares.c`, `cf-dns.c`, and proxy filters confirms these components are part of the default library build.
- The comment `Shared between CMakeLists.txt and Makefile.am` is the main maintenance signal: this file is expected to stay generator-neutral and synchronized.
