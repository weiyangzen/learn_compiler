# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/demos/calc-ast-dune/syntax.ml

## Purpose

This OCaml module defines the AST used by the calculator AST demo.

## Important APIs/Data Structures

Important types include `unop`, `binop`, `'a located`, `expr`.

## Control Flow

Control flow is mostly embodied in pure definitions that are consumed by other modules.

## Dependencies

The module depends on Menhir, OCaml standard library, or demo-local modules referenced by qualified names.

## Integration Points

It integrates with sibling lexer/parser files and demo build rules to form an executable example.

## Risks

Most risks are semantic: parser state handling, AST invariants, or witness/graph assumptions can be broken without obvious syntax failures.

## Test/Build Signals

Build confidence comes from the associated demo makefiles or dune wrappers that compile and run this module with generated parser artifacts.
