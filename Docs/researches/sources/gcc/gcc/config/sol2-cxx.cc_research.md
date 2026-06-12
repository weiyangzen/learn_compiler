# Research: sources/gcc/gcc/config/sol2-cxx.cc

## Purpose
This file implements the Solaris-specific C++ hook that preserves historical libstdc++ ABI behavior by forcing a small set of system-header types to remain mangled as though they were in the global namespace.

## Important APIs/Data Structures
- Hook implementation `solaris_cxx_decl_mangling_context`.
- Cached GTY-managed array `force_global_identifiers` containing `div_t`, `ldiv_t`, `lconv`, and `tm`.
- C++ front-end predicates such as `DECL_NAMESPACE_STD_P`, `CP_DECL_CONTEXT`, and `global_namespace`.

## Control Flow
On first use, the hook initializes the identifier cache. For each queried declaration, it verifies that the declaration is in namespace `std`; if the name matches one of the preserved historical types, it returns `global_namespace`, otherwise it returns `NULL_TREE` to leave normal mangling unchanged.

## Dependencies
It depends on C++ front-end tree structures and on Solaris system-header behavior described in the comments. The GTY annotation ensures the cached identifiers participate in GCC's garbage collection.

## Integration Points
`sol2.h` installs this function as `TARGET_CXX_DECL_MANGLING_CONTEXT`, so the C++ front end consults it during mangling decisions. `sol2-stubs.cc` provides a no-op replacement when the C++ front end is absent.

## Risks
The hook deliberately encodes a compatibility workaround tied to a historical ABI window. If Solaris headers or libstdc++ ABI expectations change, this forced global-context mapping could become obsolete or actively wrong.

## Test/Build Signals
The main signals are ABI and mangling tests for the affected types when compiling Solaris-targeted C++ code. Build coverage also requires the function to compile cleanly against current `cp-tree` interfaces and GC annotations.
