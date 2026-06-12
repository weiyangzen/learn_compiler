# Research: sources/gcc/gcc/rust/ast/rust-ast-dump.cc

## Purpose
`rust-ast-dump.cc` implements the final text emitter on top of `TokenCollector`. Its job is to turn collected `CollectItem` records into human-readable Rust-like output with configurable comments and node descriptions.

## Important APIs/data structures
The file implements two constructors for `Dump`, the static spacing helper `Dump::require_spacing`, the static debug entrypoint `Dump::debug`, and the root dispatchers `go(AST::Crate&)` and `go(AST::Item&)`. The implementation consumes `TokenPtr` and `CollectItem` values generated elsewhere and writes to the stored `std::ostream &stream`.

## Control flow
Construction selects a default configuration that hides internal comments and node descriptions but keeps regular comments. `go(...)` delegates to the templated `process(...)` routine declared in the header. `require_spacing` is the only nontrivial local algorithm: it decides whether adjacent tokens need a space based on the current token ID and the previous token ID. The global `debug(...)` wrappers simply forward into `Dump::debug`, and the crate overload dumps each inner attribute and item separately.

## Dependencies
Direct includes are `rust-ast-dump.h` and `rust-expr.h`. Runtime behavior depends on `TokenCollector`, token IDs such as `EXCLAM`, `LEFT_PAREN`, `COMMA`, `DOT`, and the AST `Visitable` interface supplied through the header.

## Integration points
This file is the concrete rendering stage for the collector defined in `rust-ast-collector.{h,cc}`. It is also exposed to debugger-oriented workflows through both the static `Dump::debug` method and global `debug(...)` functions, making it a convenient inspection hook for any AST node or full crate.

## Risks
Spacing policy is hand-maintained and token-ID based, so new token kinds or unusual lexical combinations can produce formatting glitches if `require_spacing` is not updated. The crate-level global `debug` function does not call `Dump::go(crate)` but manually iterates attributes and items, which is simple but duplicates root behavior. The file prioritizes readable debug output, not round-trippable source fidelity.

## Test/build signals
The implementation is compact and deterministic, with little mutable state beyond the output stream. Build success strongly depends on `TokenCollector` and token enums remaining consistent. There are no dedicated tests here, but the presence of debugger-oriented helpers is a signal that this file is expected to be exercised interactively during frontend development.
