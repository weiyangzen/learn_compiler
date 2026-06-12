# Research: sources/cmake/Source/cmString.cxx
## Purpose
Implements the non-template behavior of `cm::String`, CMake's nullable/borrowed/owned string value type.

## Important APIs/Data Structures
Important methods are `internally_mutate_to_stable_string`, `is_stable`, `stabilize`, `str_if_stable`, `str`, `c_str`, `insert`, `erase`, `substr`, and `copy`. The implementation uses a shared `std::string` plus a `string_view`, with `empty_string_` representing the stable null/empty case.

## Control Flow
Stable-access APIs either return the existing owned string or mutate the object into an owned string first. Mutation-heavy methods allocate a new `std::string`, populate it from the current view, and then move-assign it back into the `String`.

## Dependencies
Depends on `cmString.hxx`, standard strings and streams, and standard exceptions.

## Integration Points
Backs every template and operator declared in `cmString.hxx`, including `IntoString<char*>` and `AsStringView<String>`. Any caller relying on `c_str()` or `str()` semantics goes through this file.

## Risks
The implementation explicitly assumes only one thread mutates a given instance at a time, even when buffers are shared. `c_str()` and `str()` can mutate borrowed or substring instances, so seemingly read-only calls may allocate and change internal state.

## Test/Build Signals
Out-of-range checks in `erase` and `substr` raise standard exceptions, which are useful runtime signals. Good tests would cover null, borrowed, owned, and substring states plus mutation after copying.
