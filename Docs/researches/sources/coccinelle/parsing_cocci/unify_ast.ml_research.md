# Research: sources/coccinelle/parsing_cocci/unify_ast.ml

## Purpose
`unify_ast.ml` answers a conservative question: can one parsed pattern possibly match subterms of another? It implements structural unification over `Ast_cocci` patterns and exposes a weaker `NO`/`MAYBE` result instead of a binding environment.

## Important APIs/data structures
- `type res = NO | MAYBE` is the public decision result.
- `module type Behaviour` abstracts metavariable comparison policy.
- `UnifyBehaviour` treats metavariables as matching anything; `TypeCompatibleBehaviour` requires meta-identifier compatibility.
- `module Unifier (B : Behaviour)` implements the full structural traversal.
- Key helpers include `unify_mcode`, `unify_option`, `unify_lists`, `unify_dots`, and the large mutually recursive family beginning with `unify_ident`, `unify_expression`, and `unify_statement`.

## Control flow
- The generic `Unifier` recursively compares two AST terms constructor-by-constructor.
- Dots handling is centralized in `unify_lists`/`unify_dots`, which compute a common prefix and allow either side's dots node to stop the comparison early.
- Disjunctions use existential semantics via `List.exists`; conjunctions use universal semantics via `List.for_all`.
- `unify_statement_dots` applies the permissive `Unify` behavior to statement-dots containers and maps boolean success to `MAYBE` or `NO`.
- `fullType_compatible` and `typeC0_compatible` use the stricter `TypeCompatible` behavior for type comparisons, with AST0 types first lowered through `Ast0toast.typeC`.

## Dependencies
- Depends on `Ast_cocci` for the compared tree shape.
- Uses `Visitor_ast.combiner` in helper functions like `subexp` and `subtype` to search inside rule elements.
- Uses `Ast0toast` for AST0-to-AST type conversion and `Common.id` for disjunction/conjunction folding.

## Integration points
- This module is a semantic utility for later analyses that need overlap/compatibility checks between patterns rather than exact equality.
- Type-compatibility entry points are a bridge between AST0 type inference results and AST-level structural comparison.

## Risks
- The module deliberately over-approximates by treating many metavariables as matching anything, so `MAYBE` can be noisy.
- Several optional/unsupported shapes raise `failwith`, notably `OptIdent` and `OptStm`.
- The code is large and constructor-sensitive; AST evolution can easily leave holes in the recursive comparison matrix.

## Test/build signals
- Build-time coverage is strong because the file touches most of `Ast_cocci`.
- Indirect validation comes from any pipeline step that prunes rules or checks compatibility before matching.
