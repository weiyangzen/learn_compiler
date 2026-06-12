# Research: sources/cmake/Source/cmRST.h

## Purpose
Declares the `cmRST` helper that translates a limited RST/Sphinx input format into plain-text help output.

## Important APIs/data structures
The public surface is intentionally small: the constructor takes an output stream and documentation root, and `ProcessFile` processes one file. Most of the design is in private enums (`Include`, `Markup`, `Directive`) plus regex/state members that encode the parser state machine.

## Control flow
The header shows a line-oriented parser split into `ProcessRST`, `ProcessModule`, `ProcessLine`, directive-specific handlers, substitution expansion, and include processing. `Reset` and `UnindentLines` are key lifecycle helpers for completing a markup block before the parser resumes normal text handling.

## Dependencies
Uses `std::map`, `std::set`, `std::vector`, `std::string`, and `cmsys::RegularExpression`. The `cmConfigure.h` include and `IWYU pragma: keep` indicate it is part of the project’s exported internal interface pattern.

## Integration points
This class is meant to be instantiated by command-line help generation code. The `DocRoot`, `DocDir`, replacement table, and include-depth state make it a reusable parser object rather than a pure utility namespace.

## Risks
The interface hides a large amount of mutable parser state, so downstream code cannot meaningfully influence or inspect parser progress. Any change to the regex members or enum meanings can alter parsing semantics across all call sites.

## Test/build signals
The class comment documents the expected companion docs/tests to update when behavior changes, which is unusual for a header and signals that parser behavior is treated as user-visible compatibility surface.
