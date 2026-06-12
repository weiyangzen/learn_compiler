# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/demos/calc-inspection-dune/ErrorReporting.mli

## Purpose

This OCaml module implements generic Menhir inspection-based error reporting helpers.

## Important APIs/Data Structures

Important types include `explanation`. Published interface values include `terminal2token`, `item`, `past`, `future`, `goal`, `entry`. Nested modules or functor boundaries include `Make`. Direct opened dependencies include `I`.

## Control Flow

Control flow is mostly embodied in pure definitions that are consumed by other modules. Where functors or interpreter modules appear, runtime behavior depends on parser state or external module arguments.

## Dependencies

The module directly depends on opened modules `I`.

## Integration Points

It integrates with sibling lexer/parser files and demo build rules to form an executable example.

## Risks

Interface files can drift from implementations; compile-time checks catch mismatches, but stale signatures still mislead maintainers.

## Test/Build Signals

Build confidence comes from the associated demo makefiles or dune wrappers that compile and run this module with generated parser artifacts.
