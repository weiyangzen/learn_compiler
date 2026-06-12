# Research: sources/gcc/gcc/substring-locations.h

## Purpose
`substring-locations.h` declares the data structures used to describe and lazily recover source locations for substrings inside string literals. It also exposes a helper abstraction for diagnostics that want to talk about specific format specifiers or fragments rather than the whole string token.

## Important APIs/Data Structures
- `substring_loc` stores the string's coarse `location_t`, the string type, and caret/start/end indexes relative to the string contents.
- `substring_loc::get_location(location_t *)` is the deferred-resolution API; it returns `NULL` on success or a developer-facing error string on failure.
- `format_string_diagnostic_t` bundles a format-string substring, optional labels, an optional parameter location/label, and an optional corrected replacement substring.
- `emit_warning_va`, `emit_warning_n_va`, `emit_warning`, and `emit_warning_n` provide the public warning-emission interface.
- `get_location_within_string(...)` is exposed as an implementation detail for language hooks implementing `LANG_HOOKS_GET_SUBSTRING_LOCATION`.

## Control Flow
- The intended use is: build a `substring_loc` from a parsed format string, defer actual location reconstruction until diagnostics are emitted, and then let `format_string_diagnostic_t` handle warning construction and fallback behavior.
- The API design intentionally postpones expensive string reparsing until a diagnostic is unavoidable.

## Dependencies
- Depends on GCC diagnostic types such as `range_label`, `diagnostics::option_id`, `diagnostics::file_cache`, and `location_t`.
- Uses frontend/libcpp types like `cpp_reader`, `string_concat_db`, and `cpp_ttype` in the hook-facing helper declaration.
- Requires tree type visibility because `substring_loc` stores the string's `tree` type.

## Integration Points
- Language frontends supply the actual substring-location recovery logic through a language hook.
- Diagnostic sites in format checking and similar analyses use `format_string_diagnostic_t` to share a common highlighting/fix-it policy.
- The helper declaration supports libcpp-based reparsing for C-family frontends without forcing consumers to know that implementation.

## Risks
- The index-based API assumes callers compute `caret_idx`, `start_idx`, and `end_idx` correctly relative to the string data; bad indexes would produce misleading diagnostics.
- Because recovery is deferred, bugs can surface far from the original parse site and may be harder to trace.
- The developer-oriented error-string contract means callers must be prepared to fall back for end users rather than surfacing internal failure messages.

## Test/Build Signals
- Signature coupling with diagnostic and frontend hook infrastructure makes build failures likely if related APIs change.
- Functional validation comes from diagnostics tests that check exact caret/range placement for format-string warnings and macro-expansion cases.
