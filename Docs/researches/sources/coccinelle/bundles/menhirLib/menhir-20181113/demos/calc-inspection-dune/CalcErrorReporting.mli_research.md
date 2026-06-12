# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/demos/calc-inspection-dune/CalcErrorReporting.mli

## Purpose

This OCaml module supplies parser-specific hooks needed by generic inspection-based error reporting.

## Important APIs/Data Structures

Published interface values include `terminal2token`. Direct opened dependencies include `Parser.MenhirInterpreter`.

## Control Flow

Control flow is mostly embodied in pure definitions that are consumed by other modules.

## Dependencies

The module directly depends on opened modules `Parser.MenhirInterpreter`.

## Integration Points

It integrates with sibling lexer/parser files and demo build rules to form an executable example.

## Risks

Interface files can drift from implementations; compile-time checks catch mismatches, but stale signatures still mislead maintainers.

## Test/Build Signals

Build confidence comes from the associated demo makefiles or dune wrappers that compile and run this module with generated parser artifacts.
