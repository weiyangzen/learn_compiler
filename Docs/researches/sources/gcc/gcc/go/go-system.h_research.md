# Research: sources/gcc/gcc/go/go-system.h

## Purpose
This header is the standard include umbrella for GCCGo C++ source files. It prepares the environment so C++ standard library headers, GCC system headers, hash-container compatibility shims, diagnostics helpers, and common assertion macros can coexist cleanly.

## Important APIs/Data Structures
- Early `__STDC_FORMAT_MACROS` definition to ensure format macros are visible under C++.
- Standard library includes used before GCC `system.h` poisoning.
- Compatibility macros `Unordered_map`, `Unordered_map_hash`, `Unordered_set`, `Unordered_set_hash`, switching across `std::unordered_*`, `std::tr1::unordered_*`, GNU ext hash containers, or failing hard if none exist.
- GNU ext hash specializations for `std::string` and pointer keys in the `HAVE_EXT_HASH_MAP` branch.
- Convenience macros `go_assert` and `go_unreachable` mapped to GCC's assertion/unreachable machinery.

## Control Flow
There is no runtime control flow. The header's main job is ordered inclusion and feature-selection: it picks an available unordered-container implementation, includes `<iostream>` before GCC's macro-heavy headers, then imports `system.h`, `ansidecl.h`, `coretypes.h`, and diagnostic/localization support.

## Dependencies
It depends on `config.h`, feature macros such as `HAVE_UNORDERED_MAP` / `HAVE_TR1_UNORDERED_MAP` / `HAVE_EXT_HASH_MAP`, GCC system headers, and the C++ standard library.

## Integration Points
Most Go frontend bridge implementation files include this header first. That makes it the shared portability layer for `go-gcc.cc`, `go-gcc-diagnostics.cc`, and `go-location.h`.

## Risks
Header ordering is the main risk: the comments explicitly note that some C++ and GMP/system interactions require these includes before GCC poison declarations. The fallback `#error "requires hash table type"` also makes configuration support for hash containers mandatory.

## Test/Build Signals
Configuration and build tests are the primary signal. If the include ordering or feature detection is wrong, compilation usually fails quickly in many Go bridge files rather than at runtime.
