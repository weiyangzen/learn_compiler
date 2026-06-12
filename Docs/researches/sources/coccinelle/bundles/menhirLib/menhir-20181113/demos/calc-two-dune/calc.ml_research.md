# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/demos/calc-two-dune/calc.ml

## Purpose

This OCaml module is the main entry point of a calculator demo that lexes, parses, and prints evaluation results.

## Important APIs/Data Structures

Key internal functions or values include `algebraic`, `main`, `process`, `linebuf`, `repeat`, `optional_line`.

## Control Flow

The typical flow is input acquisition, lexing, parsing, then either printing a computed result or reporting lexer/parser failure.

## Dependencies

The module depends on Menhir, OCaml standard library, or demo-local modules referenced by qualified names.

## Integration Points

It integrates with sibling lexer/parser files and demo build rules to form an executable example.

## Risks

Most risks are semantic: parser state handling, AST invariants, or witness/graph assumptions can be broken without obvious syntax failures.

## Test/Build Signals

Build confidence comes from the associated demo makefiles or dune wrappers that compile and run this module with generated parser artifacts.
