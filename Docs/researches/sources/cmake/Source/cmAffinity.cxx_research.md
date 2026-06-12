# Research: sources/cmake/Source/cmAffinity.cxx

## Purpose
Provides a platform-aware query for the CPUs that the current process is allowed to run on. It is an environmental introspection helper, not a build-graph primitive.

## Important APIs/Data Structures
- Exposes or references `cmAffinity`.

## Control Flow
Compilation is heavily gated by platform macros. At runtime the function asks libuv for the mask size, then on Windows uses `GetProcessAffinityMask` while POSIX builds use `pthread_getaffinity_np` plus CPU-set iteration to fill a `std::set<size_t>`; unsupported platforms return an empty set.

## Dependencies
- Includes `cmAffinity.h`.
- Includes `cm3p/uv.h`.

## Integration Points
Integrated with the surrounding CMake source layer through direct inclusion and calls from other Source translation units. The file primarily exchanges state through objects declared in the same Source subtree. The listed companion file `sources/cmake/Source/cmAffinity.h` is the closest local implementation/declaration partner.

## Risks
The main risk is platform drift: affinity APIs and mask sizes vary, and unsupported or partially supported systems silently collapse to an empty result. That makes absence of data ambiguous between "no affinity info" and "all processors available."

## Test/Build Signals
Compiled from `sources/cmake/Source/cmAffinity.cxx` with about 66 source lines. Contains platform-specific behavior beyond a single generic code path. Uses libuv-based helpers or headers, which indicates host/process interaction rather than pure data transformation.
