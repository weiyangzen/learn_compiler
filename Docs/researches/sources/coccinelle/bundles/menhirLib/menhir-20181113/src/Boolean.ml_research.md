# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Boolean.ml

## Purpose

This OCaml module defines a small boolean abstraction used by Menhir internals.

## Important APIs/Data Structures

Important types include `property`. Key internal functions or values include `bottom`, `equal`, `is_maximal`, `union`.

## Control Flow

Control flows through helper definitions such as `bottom`, `equal`, `is_maximal`, `union`, with later definitions composing earlier transformations.

## Dependencies

The module depends on Menhir, OCaml standard library, or demo-local modules referenced by qualified names.

## Integration Points

It integrates with the Menhir compilation pipeline or runtime support library through the interfaces referenced here.

## Risks

Most risks are semantic: parser state handling, AST invariants, or witness/graph assumptions can be broken without obvious syntax failures.

## Test/Build Signals

Build confidence comes from OCaml compilation against the declared interface and from grammar-processing paths that exercise this module.
