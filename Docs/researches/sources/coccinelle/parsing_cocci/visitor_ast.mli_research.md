# Research: sources/coccinelle/parsing_cocci/visitor_ast.mli

## Purpose
`visitor_ast.mli` defines the generic visitor API for `Ast_cocci`, exposing both fold-style combiners and rebuild-style traversals with fine-grained override hooks.

## Important APIs/data structures
- `type 'a combiner` and `val combiner` define the fold interface.
- `type rebuilder` and `val rebuilder` define the rebuilding interface.
- The records cover nearly all AST categories, including top-level nodes, `anything`, and specialized dots containers.
- Hook types such as `cmcode`, `ccode`, `rmcode`, and `rcode` document the callback protocol: callers receive the current visitor plus a continuation/default traversal.

## Control flow
- The interface is continuation-oriented: custom callbacks can wrap, replace, or extend the default recursive walk.
- Default hooks are provided through `cmcodefn`/`cdonothingfn` and `rmcodefn`/`rdonothingfn`, so callers can specialize only the nodes they need.

## Dependencies
- Depends broadly on `Ast_cocci` types and wrappers.

## Integration points
- This interface is core shared infrastructure for AST-level passes in `parsing_cocci`.
- Modules building analysis passes use `combiner`; normalization and transformation passes use `rebuilder`.

## Risks
- The API surface is large, which increases maintenance burden and coupling to AST evolution.
- Misusing the continuation protocol can silently alter traversal completeness.

## Test/build signals
- Signature changes here ripple into many dependent modules, making this interface a high-value build break detector.
- Practical runtime validation comes from the breadth of downstream users rather than dedicated tests in this file.
