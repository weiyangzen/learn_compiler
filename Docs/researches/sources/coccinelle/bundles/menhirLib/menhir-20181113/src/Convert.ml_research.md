# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Convert.ml

## Purpose

This OCaml module adapts between traditional lexbuf-driven parser APIs and revised supplier-style parser APIs.

## Important APIs/Data Structures

Important types include `('token, 'semantic_value) traditional`, `('token, 'semantic_value) revised`. Key internal functions or values include `traditional2revised`, `lexbuf`, `lexer`, `token`, `revised2traditional`. Nested modules or functor boundaries include `Simplified`.

## Control Flow

Control flows through helper definitions such as `traditional2revised`, `lexbuf`, `lexer`, `token`, `revised2traditional`, with later definitions composing earlier transformations. Where functors or interpreter modules appear, runtime behavior depends on parser state or external module arguments.

## Dependencies

The module depends on Menhir, OCaml standard library, or demo-local modules referenced by qualified names.

## Integration Points

It integrates with the Menhir compilation pipeline or runtime support library through the interfaces referenced here.

## Risks

Most risks are semantic: parser state handling, AST invariants, or witness/graph assumptions can be broken without obvious syntax failures.

## Test/Build Signals

Build confidence comes from OCaml compilation against the declared interface and from grammar-processing paths that exercise this module.
