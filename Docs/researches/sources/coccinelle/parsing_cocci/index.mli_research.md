# Research: sources/coccinelle/parsing_cocci/index.mli

## Purpose
This interface publishes the constructor-indexing API for many `Ast0_cocci` node families.

## Important APIs/data structures
- Exports one classifier per AST family, all returning `int list`.
- Includes dot-list classifiers (`expression_dots`, `statement_dots`, etc.) and node classifiers (`ident`, `expression`, `typeC`, `statement`, `top_level`, and others).

## Control flow
The interface encodes a dispatch model:
1. callers know the node family statically,
2. invoke the matching classifier,
3. receive a structural integer signature suitable for indexing or comparison.

## Dependencies
- The signature depends heavily on `Ast0_cocci` types across most parser AST families.

## Integration points
- Because every family has a dedicated function, callers avoid unsafe coercions or generic “anything” indexing.
- Exporting `top_level` alongside lower-level families indicates the same indexing scheme spans complete parsed units and leaf terms.

## Risks
- `int list` is opaque and easy to misuse if consumers make assumptions about specific numeric values.
- Any AST family added elsewhere requires parallel signature expansion here to remain comprehensive.

## Test/build signals
- The `.mli` serves as a compile-time checklist of supported node families.
- Signature drift between AST evolution and classifier coverage should show up during compilation of implementation or consumers.
