# Research: sources/gcc/gcc/d/dmd/version.h

## Purpose
Defines the AST node types for compile-time `debug` and `version` symbols.

## Important APIs/data structures
`DebugSymbol` and `VersionSymbol` both derive from `Dsymbol` and expose `syntaxCopy`, `kind`, and `accept`.

## Control flow
Parsing creates these symbols, semantic analysis registers or resolves them against global and module-local version/debug sets, and conditional declarations/statements later query those sets.

## Dependencies
Depends on `dsymbol.h`.

## Integration points
`module.h` and `globals.h` both store debug/version identifier collections, and `visitor.h` includes these nodes in the symbol traversal hierarchy.

## Risks
The nodes are simple, but version/debug symbol handling is context-sensitive and global-state driven. Incorrect symbol registration can silently change conditional compilation behavior.

## Test/build signals
Signals include expected `debug`/`version` conditional activation and correct duplication/copying in template or mixin contexts.
