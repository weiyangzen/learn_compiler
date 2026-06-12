# Research: sources/cmake/Source/cmExpandedCommandArgument.cxx

## Purpose
Implements a lightweight value object for an already-expanded command argument plus quoting metadata.

## Important APIs/data structures
- Constructors initialize `Value` and `Quoted`.
- Accessors: `GetValue()` and `WasQuoted()`.
- Convenience comparisons: `operator==(char const*)` and `operator==(std::string const&)`.
- `empty()` forwards the emptiness check to the wrapped string.

## Control flow
- There is no branching beyond direct field returns and string comparisons.
- The implementation is intentionally trivial so callers can cheaply pass and inspect expanded arguments.

## Dependencies
- Only standard-library move support is needed in the implementation.
- The real semantic dependency is on the paired header’s `Value` and `Quoted` fields.

## Integration points
- Intended for parser/evaluator stages that need to remember whether an argument came from quoted syntax after expansion.
- Equality helpers make it easy for command handlers to compare arguments against keyword literals.

## Risks
- The type records only final string content plus a quoted bit; richer source-location or token provenance is deliberately absent.
- Callers may overinterpret `Quoted` as preserving all original syntax details when it only preserves one dimension.

## Test/build signals
- The tiny implementation is mainly compile/link glue for the value type.
- Useful tests are simple behavioral checks for move construction, equality, and quoted-flag preservation.
