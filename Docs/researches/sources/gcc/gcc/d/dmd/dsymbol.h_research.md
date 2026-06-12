# Research: sources/gcc/gcc/d/dmd/dsymbol.h

## Purpose
This header defines the root symbol hierarchy for the DMD front end. It models named semantic entities, scoped symbol containers, symbol tables, visibility and pass-tracking state, and a large family of type-query helpers.

## Important APIs/data structures
- `Dsymbol`: base class with `ident`, `parent`, `csym`, deferred semantic scope, source location, semantic-pass state, and many classification/query methods (`isFuncDeclaration`, `isAggregateDeclaration`, etc.).
- `ScopeDsymbol`: scope-producing symbol with `members`, `symtab`, imported scopes, and package-access caches.
- Supporting enums/structs:
  - `ThreeState`
  - `Visibility`
  - `PASS`
  - `SearchOpt`
  - `FieldState`
  - `Ungag`
- Specialized scope/symbol helpers:
  - `WithScopeSymbol`
  - `ArrayScopeSymbol`
  - `OverloadSet`
  - `ForwardingScopeDsymbol`
  - `ExpressionDsymbol`
  - `CAsmDeclaration`
  - `DsymbolTable`
- Namespace APIs such as `search`, `include`, `setScope`, `importAll`, deferred semantic queues, and `hasPointers`.

## Control flow
This header encodes the compiler's semantic-traversal model. `PASS` tracks how far a symbol has progressed; `ScopeDsymbol` manages nested/imported symbol visibility; helper query methods let later phases branch by concrete symbol type without RTTI overhead; and deferred semantic queues allow symbols to re-enter later passes once dependencies resolve.

## Dependencies
- `ast_node.h`, `globals.h`, `arraytypes.h`, `visitor.h`
- Numerous forward declarations for the rest of the AST.

## Integration points
- Almost every AST header in this subset builds on `Dsymbol` or `ScopeDsymbol`.
- `decl.cc` queries declaration/aggregate/function subclasses through the helper predicates and consumes `csym` as the GCC back-end handle.
- Documentation, semantic analysis, lookup, and import resolution all rely on this shared symbol model.

## Risks
- This is one of the highest-coupling headers in the front end; errors in pass tracking or symbol classification propagate widely.
- The large family of `isX()` helpers must stay synchronized with the concrete class encoding used in the implementation.
- Deferred semantic behavior can hide ordering bugs until late in compilation.

## Test/build signals
- Virtually all front-end compilation is a signal because symbol lookup, pass progression, and scope handling are foundational.
- Regressions show up as lookup ambiguity, inaccessible/missing members, bad import visibility, or pass-order crashes.
