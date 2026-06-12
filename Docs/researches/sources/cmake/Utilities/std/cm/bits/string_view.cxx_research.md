# Research: sources/cmake/Utilities/std/cm/bits/string_view.cxx

## Purpose

This translation unit implements CMake's fallback `cm::string_view` behavior when the host standard library does not provide `std::string_view`. It supplies the out-of-line operations for bounds-checked access, copying, substring extraction, comparisons, searches, stream insertion, string append, and hashing.

## Important APIs/Data Structures

- The implementation is compiled only when `CMake_HAVE_CXX_STRING_VIEW` is not defined.
- Core methods implemented here include `at`, `copy`, `substr`, and the `compare` overload family.
- Search-related methods cover `find`, `rfind`, `find_first_of`, `find_last_of`, `find_first_not_of`, and `find_last_not_of`, each with overloads for `string_view`, `char`, `char const*`, and counted strings where applicable.
- Non-member integrations include `operator<<(std::ostream&, string_view)`, `operator+=(std::string&, string_view)`, and `std::hash<cm::string_view>::operator()`.
- The hash implementation uses a 64-bit FNV-1a algorithm based on KWIML integer typedefs.

## Control Flow

- Bounds-checked APIs (`at`, `copy`, `substr`) throw `std::out_of_range` when the caller supplies an invalid starting position.
- Comparison logic first compares the shared prefix with `traits_type::compare`, then resolves length differences if the prefix matches.
- Search methods are straightforward loop-based scans rather than delegating to a platform library implementation, with forward and reverse traversal depending on the method.
- The translation unit has a compile-time fallback split: real methods are emitted only without native string-view support, otherwise it emits a dummy `cm_string_view_cxx()` function to avoid an empty translation unit.

## Dependencies

- The file depends on the associated `cm/string_view` declaration header.
- In fallback mode it uses `<algorithm>`, `<ostream>`, `<stdexcept>`, and `<cm3p/kwiml/int.h>`.
- The implementation relies on `traits_type` and stored members such as `data_` and `size_` declared in the associated header.

## Integration Points

- This file is one of the concrete sources listed in `sources/cmake/Utilities/std/CMakeLists.txt` for the `cmstd` compatibility library.
- `fs_path.cxx` depends on `cm::string_view`, so this fallback is part of the path implementation story on platforms without native `std::string_view`.
- The `std::hash<cm::string_view>` specialization enables use of `cm::string_view` in hash-based containers across the compatibility layer.

## Risks

- The search implementations are simple nested scans, so they favor portability and predictability over highly optimized library intrinsics.
- Because this is a non-owning view type, all operations assume the underlying character storage remains valid; misuse by callers can produce dangling views.
- Behavioral differences from the vendor `std::string_view` implementation are possible because this file reimplements the algorithms manually.

## Test/Build Signals

- The `#ifndef CMake_HAVE_CXX_STRING_VIEW` gate is the clearest build signal: this file is there to keep older toolchains compiling.
- The explicit exception messages in `at`, `copy`, and `substr` are useful runtime signals for tests that verify bounds handling.
- The dummy `cm_string_view_cxx()` function shows the file is expected to compile cleanly even when native support exists and the fallback body is skipped.
