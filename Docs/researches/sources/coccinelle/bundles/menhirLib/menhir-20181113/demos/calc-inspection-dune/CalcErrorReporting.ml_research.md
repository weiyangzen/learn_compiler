# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/demos/calc-inspection-dune/CalcErrorReporting.ml

## Purpose

This OCaml module supplies parser-specific hooks needed by generic inspection-based error reporting.

## Important APIs/Data Structures

Key internal functions or values include `terminal2token`. Direct opened dependencies include `Parser`, `Parser.MenhirInterpreter`.

## Control Flow

Control flows through helper definitions such as `terminal2token`, with later definitions composing earlier transformations.

## Dependencies

The module directly depends on opened modules `Parser`, `Parser.MenhirInterpreter`.

## Integration Points

It integrates with sibling lexer/parser files and demo build rules to form an executable example.

## Risks

Most risks are semantic: parser state handling, AST invariants, or witness/graph assumptions can be broken without obvious syntax failures.

## Test/Build Signals

Build confidence comes from the associated demo makefiles or dune wrappers that compile and run this module with generated parser artifacts.
