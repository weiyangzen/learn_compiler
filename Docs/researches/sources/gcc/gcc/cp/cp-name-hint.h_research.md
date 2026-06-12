# Research: sources/gcc/gcc/cp/cp-name-hint.h

## Purpose

`cp-name-hint.h` is a narrow adapter header that exposes C++ frontend name-suggestion helpers while insulating the rest of the C++ frontend from inclusion quirks in the shared `c-family/name-hint.h` interface.

## Important APIs/Data Structures

- `name_hint`: not defined here, but this header is explicitly about making that shared type safely available to C++ frontend code.
- Declared suggestion entry points:
  - `suggest_alternatives_for(location_t, tree, bool)`
  - `suggest_alternatives_in_other_namespaces(location_t, tree)`
  - `maybe_suggest_missing_header(location_t, tree, tree)`
  - `suggest_alternative_in_explicit_scope(location_t, tree, tree)`
  - `suggest_alternative_in_scoped_enum(tree, tree)`

These APIs indicate the header participates in diagnostic-quality improvements for unresolved names, namespace mistakes, missing includes, explicit-scope lookups, and scoped-enum misuse.

## Control Flow

This file has no executable control flow. Its role is compile-time interface shaping:

- It wraps inclusion of `c-family/name-hint.h`.
- It centralizes the C++ frontend's declarations for generating `name_hint` results.
- Callers elsewhere in the frontend can include this wrapper rather than directly depending on the shared header's workaround-heavy inclusion pattern.

## Dependencies

- Directly depends on `c-family/name-hint.h`.
- The function signatures depend on GCC frontend core types like `location_t` and `tree`, meaning consumers are expected to already live in the C++ frontend context where those types are visible.

## Integration Points

- Diagnostic code in the C++ frontend can include this header to request structured name suggestions.
- The functions declared here bridge C++ semantic lookup failures to the shared `name_hint` representation used by GCC diagnostics.
- Because the header exists specifically to limit exposure to the inclusion issue described in the shared header, it is also an integration boundary for compile hygiene.

## Risks

- The file is small, but it sits on a fragile compile-time boundary. If the underlying `name_hint` inclusion problem changes, this wrapper must stay synchronized or frontend builds may break in non-obvious include-order-dependent ways.
- All declared APIs traffic in `tree` nodes, so callers can easily ask for suggestions on partially processed or erroneous semantic objects; robustness depends on implementations elsewhere handling those states well.
- Since this is declaration-only, signature drift between this header and implementations would not be caught until compile/link time in consumers.

## Test/Build Signals

- There are no runtime tests or selftests in the header itself.
- The main build signal is successful inclusion from multiple C++ frontend translation units without macro or declaration conflicts.
- Functional coverage would come from diagnostics tests exercising misspelled names, namespace lookup alternatives, missing-header hints, explicit-scope mistakes, and scoped-enum lookup suggestions.
