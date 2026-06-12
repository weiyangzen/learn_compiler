# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/CheckSafeParameterizedGrammar.ml

## Purpose

This OCaml module checks whether a parameterized grammar can be safely expanded without non-termination.

## Important APIs/Data Structures

Important types include `formal`, `edge`, `node`. Key internal functions or values include `value`, `debug`, `formals`, `arity`, `successors_parameter`, `nt`, `successors_producer`, `successors_branch`, `successors`, `rule` .... Nested modules or functor boundaries include `Run`, `G`, `T`. Direct opened dependencies include `Stdcompat`, `Syntax`, `G`.

## Control Flow

Control flows through helper definitions such as `value`, `debug`, `formals`, `arity`, `successors_parameter`, `nt`, with later definitions composing earlier transformations. Where functors or interpreter modules appear, runtime behavior depends on parser state or external module arguments.

## Dependencies

The module directly depends on opened modules `Stdcompat`, `Syntax`, `G`.

## Integration Points

It integrates with the Menhir compilation pipeline or runtime support library through the interfaces referenced here.

## Risks

Most risks are semantic: parser state handling, AST invariants, or witness/graph assumptions can be broken without obvious syntax failures.

## Test/Build Signals

Build confidence comes from OCaml compilation against the declared interface and from grammar-processing paths that exercise this module.
