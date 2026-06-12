# Research: sources/gcc/gcc/c-family/known-headers.h

## Purpose
This header declares the public interface for missing-header and related deferred diagnostic suggestions. It is the API layer above the name-to-header mapping logic in `known-headers.cc`.

## Important APIs/Data Structures
- Lookup functions:
  - `get_c_stdlib_header_for_name`
  - `get_cp_stdlib_header_for_name`
  - `get_c_stdlib_header_for_string_macro_name`
  - `get_cp_stdlib_header_for_string_macro_name`
- Deferred-diagnostic subclasses:
  - `suggest_missing_header`
  - `suggest_missing_option`
  - `macro_like_function_used`
- Stored state:
  - header suggestion keeps `m_name_str` and `m_header_hint`
  - option suggestion keeps `m_name_str` and `diagnostics::option_id`
  - macro-like-function note keeps `m_name_str`

## Control Flow
- No runtime logic in the header itself.
- The classes are designed for RAII-style deferred emission: callers create them while building a primary diagnostic, then either let them emit or explicitly suppress them later.

## Dependencies
- `deferred_diagnostic` from `name-hint.h`
- `location_t` and `diagnostics::option_id` from GCC diagnostics infrastructure

## Integration Points
- Consumed by code that wants to attach a header/option/macro-usage hint to a `name_hint` or similar undeclared-name diagnostic.
- Implemented in `sources/gcc/gcc/c-family/known-headers.cc`.

## Risks
- The header exposes destructor-based behavior without showing the emitted wording, so callers need to understand the lifetime model from the implementation.
- Option suggestions assume a valid nonzero `option_id`.

## Test/Build Signals
- Build signal is successful compilation and linkage with `known-headers.cc`.
- Diagnostics tests around undeclared names and header fix-its are the most direct verification path.
