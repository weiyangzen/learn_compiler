# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/demos/calc-inspection-dune/ErrorReporting.ml

## Purpose

This OCaml module implements generic Menhir inspection-based error reporting helpers.

## Important APIs/Data Structures

Important types include `explanation`. Published interface values include `terminal2token`. Nested modules or functor boundaries include `Make`. Direct opened dependencies include `MenhirLib.General`, `I`, `User`.

## Control Flow

Control flows through helper definitions such as `item`, `past`, `future`, `prod`, `rhs`, `goal`, with later definitions composing earlier transformations. Where functors or interpreter modules appear, runtime behavior depends on parser state or external module arguments.

## Dependencies

The module directly depends on opened modules `MenhirLib.General`, `I`, `User`.

## Integration Points

It integrates with sibling lexer/parser files and demo build rules to form an executable example.

## Risks

Most risks are semantic: parser state handling, AST invariants, or witness/graph assumptions can be broken without obvious syntax failures.

## Test/Build Signals

Build confidence comes from the associated demo makefiles or dune wrappers that compile and run this module with generated parser artifacts.
