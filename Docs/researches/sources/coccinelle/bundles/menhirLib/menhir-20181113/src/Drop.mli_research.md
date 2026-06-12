# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Drop.mli

## Purpose

This OCaml module translates parameterized `Syntax` grammars into `UnparameterizedSyntax` grammars by removing parameter wrappers.

## Important APIs/Data Structures

Published interface values include `drop`.

## Control Flow

Control flow is mostly embodied in pure definitions that are consumed by other modules.

## Dependencies

The module depends on Menhir, OCaml standard library, or demo-local modules referenced by qualified names.

## Integration Points

It integrates with the Menhir compilation pipeline or runtime support library through the interfaces referenced here.

## Risks

Interface files can drift from implementations; compile-time checks catch mismatches, but stale signatures still mislead maintainers.

## Test/Build Signals

Build confidence comes from OCaml compilation against the declared interface and from grammar-processing paths that exercise this module.
