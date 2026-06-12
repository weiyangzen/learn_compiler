# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Convert.mli

## Purpose

This OCaml module adapts between traditional lexbuf-driven parser APIs and revised supplier-style parser APIs.

## Important APIs/Data Structures

Important types include `('token, 'semantic_value) traditional`, `('token, 'semantic_value) revised`. Published interface values include `traditional2revised`, `revised2traditional`. Nested modules or functor boundaries include `Simplified`.

## Control Flow

Control flow is mostly embodied in pure definitions that are consumed by other modules. Where functors or interpreter modules appear, runtime behavior depends on parser state or external module arguments.

## Dependencies

The module depends on Menhir, OCaml standard library, or demo-local modules referenced by qualified names.

## Integration Points

It integrates with the Menhir compilation pipeline or runtime support library through the interfaces referenced here.

## Risks

Interface files can drift from implementations; compile-time checks catch mismatches, but stale signatures still mislead maintainers.

## Test/Build Signals

Build confidence comes from OCaml compilation against the declared interface and from grammar-processing paths that exercise this module.
