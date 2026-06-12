# Research: sources/gcc/gcc/c-family/name-hint.h

## Purpose
This header defines the small abstraction layer used to attach spelling suggestions and optional follow-up notes to undeclared-name diagnostics. It separates the main “did you mean” text from deferred notes that may or may not be emitted.

## Important APIs/Data Structures
- `enum lookup_name_fuzzy_kind`
  - `FUZZY_LOOKUP_TYPENAME`
  - `FUZZY_LOOKUP_FUNCTION_NAME`
  - `FUZZY_LOOKUP_NAME`
- `class deferred_diagnostic`
  - stores `location_t m_loc`
  - suppressible via `suppress()`
  - queried via `is_suppressed_p()`
  - intended to emit work in subclass destructors
- `class name_hint`
  - stores `const char *m_suggestion`
  - stores `std::unique_ptr<deferred_diagnostic> m_deferred`
  - `suggestion()`, boolean conversion, `take_deferred()`, `suppress()`
- `lookup_name_fuzzy(tree, lookup_name_fuzzy_kind, location_t)`: public fuzzy-lookup entry point returning a `name_hint`

## Control Flow
- `name_hint` is a passive container until the caller decides whether to surface the suggestion.
- If the primary warning/error is suppressed or not emitted, callers can propagate suppression to the deferred diagnostic via `name_hint::suppress()`.
- Ownership of extra notes can also be moved outward with `take_deferred()` for chained diagnostics.

## Dependencies
- GCC `tree` and `location_t` types
- C++ ownership semantics via `std::unique_ptr`

## Integration Points
- Works with `known-headers.h`, whose suggestion classes derive from `deferred_diagnostic`.
- Intended for undeclared-name and fuzzy-lookup diagnostics across C-family front ends.

## Risks
- Emission in subclass destructors is subtle and easy to misuse if object lifetime is extended unexpectedly.
- The suggestion text is stored as a raw `const char *`, so ownership must remain external and stable.

## Test/Build Signals
- Build signal is successful compilation of fuzzy-lookup and diagnostics users.
- Functional signals are diagnostics tests confirming that suggestions appear only when the primary message is emitted and disappear when suppressed.
