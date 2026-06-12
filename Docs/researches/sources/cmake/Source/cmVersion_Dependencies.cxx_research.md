# Research: sources/cmake/Source/cmVersion_Dependencies.cxx

## Purpose
Builds a runtime inventory of bundled and system third-party dependencies used by CMake, including versions and provenance.

## Important APIs/Data Structures
Implements `cmVersion::CollectDependencyInfo()`, which returns a cached `std::vector<cmVersion::DependencyInfo>`. Each entry records `name`, `version`, `type`, and an optional `cameFrom` field when a dependency is discovered transitively through another library.

## Control Flow
The function lazily fills a static vector on first call and returns it unchanged thereafter. It probes each dependency family in sequence using library-specific runtime APIs or configured constants, normalizes version strings where needed, and decides whether each component is `System` or `Bundled` based on compile-time feature macros.

## Dependencies
When not bootstrapping, it includes many third-party headers: libarchive, curl, expat, jsoncpp, KWIML, librhash, libuv, zlib, and related CMake third-party configuration glue. It also uses `cmStringAlgorithms` for prefix handling and `cmStrCat` for formatting version numbers.

## Integration Points
This code backs version-reporting surfaces that need to explain what CMake was built against, including transitively surfaced libraries such as `openssl` from curl or libarchive. It bridges build-time configuration macros with runtime library query APIs.

## Risks
The file mixes direct and transitive dependency reporting, so duplicates such as multiple `zlib` or `openssl` entries are intentional but easy for consumers to misinterpret. Runtime API availability varies by library version, and the many `#ifdef` paths mean distribution-specific builds can diverge significantly.

## Test/Build Signals
Compilation depends on optional third-party headers and version-specific APIs. The `#if !defined(CMAKE_BOOTSTRAP)` guard is a key build split, and the lazy static cache means repeated calls should be stable and inexpensive in tests.
