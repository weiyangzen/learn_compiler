# Research: sources/cmake/Source/cmExpandedCommandArgument.h

## Purpose
Declares the compact data carrier used to represent an expanded command argument along with whether the original argument was quoted.

## Important APIs/data structures
- Data members: `std::string Value` and `bool Quoted`.
- Public interface exposes construction, value access, quoted-state access, equality helpers, and `empty()`.

## Control flow
- The header defines the shape of the type but no algorithmic behavior.
- Runtime semantics come from the paired `.cxx` implementation and from caller interpretation of `Quoted`.

## Dependencies
- Depends only on `std::string` and the project’s configuration header.
- No direct dependency on parser internals, which keeps the type reusable across command-processing layers.

## Integration points
- Suitable for command parsing, argument expansion, and command dispatch code that needs a stable post-expansion representation.
- Operator overloads are aimed at command code that compares expanded arguments with known keywords.

## Risks
- The minimal API can tempt callers to add ad hoc meaning outside the type’s narrow contract.
- Because quoting is represented as one boolean, future needs for richer syntax provenance would require an incompatible extension.

## Test/build signals
- Header-only surface is small and stable; most build signal is low coupling and easy inclusion.
- Tests should focus on preserving `Quoted` through copies/moves and on equality semantics matching raw string comparison.
