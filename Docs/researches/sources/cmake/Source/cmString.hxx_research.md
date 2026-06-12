# Research: sources/cmake/Source/cmString.hxx
## Purpose
Defines `cm::String`, a custom string abstraction that can be null, borrow stable storage, or share ownership of an internal `std::string`, along with the traits and operators needed to integrate it with the rest of CMake.

## Important APIs/Data Structures
The key pieces are the `IntoString`, `AsStringView`, `IsComparable`, `StringAdd`, and `StringOpPlus` traits/templates plus the `String` class itself. `String` exposes a large string-like API: construction from many sources, view access, mutation, search/comparison methods, substring operations, and interoperability with `std::string`, `string_view`, and stream output.

## Control Flow
Most methods are inline wrappers over the underlying `string_view`, while mutating operations rebuild an owned `std::string`. Concatenation uses lazy `StringOpPlus` nodes so chained `operator+` expressions can be materialized efficiently later by `std::string`, `cm::String`, or stream output.

## Dependencies
Depends on standard strings/iterators/memory, `cm::string_view`, `cmext::string_view`, and `<shared_ptr>` through the owned-string implementation.

## Integration Points
This type is a general-purpose utility used anywhere CMake wants cheaper views than `std::string` but more ownership control than `string_view`. It also plugs into unordered containers through the `std::hash<cm::String>` specialization.

## Risks
Borrowed instances require the caller to keep the backing storage alive across copies and substrings. The class also blurs the line between view-like and owning behavior: read-style calls such as `str()` or `c_str()` may stabilize the value, and template-heavy operator support increases overload-resolution complexity.

## Test/Build Signals
The header carries most of the implementation, so template compilation across many call sites is itself a build signal. Strong runtime coverage should include null semantics, borrowed lifetime expectations, substring stability, concatenation chains, and comparison/search behavior.
