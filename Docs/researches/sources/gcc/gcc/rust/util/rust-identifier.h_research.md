# Research: sources/gcc/gcc/rust/util/rust-identifier.h

## Purpose
This header defines a compact identifier record that pairs a canonical path with a source location.

## Important APIs/data structures
- `struct RustIdent`
  - `Resolver::CanonicalPath path`
  - `location_t locus`
  - copy constructor and copy assignment.

## Control flow
- The type is a passive data holder with explicit copy semantics but no behavior beyond construction and assignment.

## Dependencies
- Includes `rust-canonical-path.h` and `rust-location.h`.

## Integration points
- Suitable for places that need to preserve both the resolved/canonicalized identity of an item and the original source location for diagnostics.
- Bridges resolver path information into later analysis phases.

## Risks
- The type does not encode whether `path` is empty or whether `locus` is valid; users must preserve those invariants externally.

## Test/build signals
- No tests or assertions are present here.
- Its simplicity means validation is mostly indirect through any code that stores and diagnoses identifiers.
