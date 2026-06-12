# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/demos/calc-param-dune/calc.ml

## Purpose

This OCaml module is the main entry point of a calculator demo that lexes, parses, and prints evaluation results.

## Important APIs/Data Structures

Important types include `number`. Key internal functions or values include `inject`, `process`, `linebuf`, `repeat`, `optional_line`. Nested modules or functor boundaries include `FloatSemantics`, `FloatParser`.

## Control Flow

The typical flow is input acquisition, lexing, parsing, then either printing a computed result or reporting lexer/parser failure. Where functors or interpreter modules appear, runtime behavior depends on parser state or external module arguments.

## Dependencies

The module depends on Menhir, OCaml standard library, or demo-local modules referenced by qualified names.

## Integration Points

It integrates with sibling lexer/parser files and demo build rules to form an executable example.

## Risks

Most risks are semantic: parser state handling, AST invariants, or witness/graph assumptions can be broken without obvious syntax failures.

## Test/Build Signals

Build confidence comes from the associated demo makefiles or dune wrappers that compile and run this module with generated parser artifacts.
