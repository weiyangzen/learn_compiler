# Research: sources/gcc/gcc/rust/util/rust-ggc.cc

## Purpose
This file implements small wrappers for interacting with GCC’s garbage-collected identifier/stringpool infrastructure from the Rust frontend.

## Important APIs/data structures
- `GGC::Ident` constructors:
  - `Ident(const char *str)`
  - `Ident(const std::string &str)`
  - `Ident(const Rust::Identifier &ident)`
- `bool Ident::operator==(const std::string &other) const`.

## Control flow
- C-string and `std::string` constructors intern names via GCC stringpool helpers `get_identifier` and `get_identifier_with_length`.
- The `Rust::Identifier` constructor delegates by converting to a string first.
- String comparison uses `maybe_get_identifier(other.c_str()) == inner`, so equality checks compare interned trees instead of raw text when possible.

## Dependencies
- Includes `rust-ggc.h`, `rust-ast.h`, and GCC’s `stringpool.h`.
- Relies on GCC `tree` identifiers and stringpool APIs.

## Integration points
- Bridges Rust frontend identifier types into GCC backend identity objects, which matters for code generation and tree construction.
- Complements the `GGC::Ident` and `GGC::ChainList` declarations in the header.

## Risks
- `operator==(std::string)` uses `maybe_get_identifier`, so comparison depends on prior interning behavior in GCC’s identifier table.
- The `Rust::Identifier` path incurs a string conversion rather than preserving interned identity directly.

## Test/build signals
- No selftests are embedded.
- Correctness is mostly exercised indirectly by successful GCC tree construction and identifier comparisons during code generation.
