# Research: sources/gcc/gcc/go/go-location.h

## Purpose
This header defines the GCC-backed `Location` value type used by the Go frontend bridge. It wraps GCC `location_t` values in a small C++ object with comparison operators.

## Important APIs/Data Structures
- Class `Location` with:
  - default constructor yielding `UNKNOWN_LOCATION`,
  - explicit constructor from `location_t`,
  - accessor `gcc_location()`.
- Inline comparison operators `operator<` and `operator==`.

## Control Flow
There is no runtime control flow beyond trivial construction and comparison. The type acts as a value wrapper that other bridge code can pass around without exposing raw `location_t` everywhere.

## Dependencies
It includes `go-system.h`, which in turn brings in GCC core types and makes `location_t` and `UNKNOWN_LOCATION` available.

## Integration Points
`go-gcc-diagnostics.cc`, `go-linemap.cc`, and many `go-gcc.cc` methods use this wrapper to attach or recover source positions. It is the common location currency on the Go frontend side of the bridge.

## Risks
The wrapper is intentionally thin, so semantics are inherited from GCC `location_t`. If GCC location encoding changes, callers may still compile while making incorrect assumptions about ordering or sentinel values.

## Test/Build Signals
Build signals are simple. Functional validation comes from any test that depends on correct source locations flowing through diagnostics, IR construction, and linemap formatting.
