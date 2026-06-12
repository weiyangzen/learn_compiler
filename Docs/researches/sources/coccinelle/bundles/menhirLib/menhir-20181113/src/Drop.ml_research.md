# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Drop.ml

## Purpose

This OCaml module translates parameterized `Syntax` grammars into `UnparameterizedSyntax` grammars by removing parameter wrappers.

## Important APIs/Data Structures

Key internal functions or values include `value`, `drop_parameter`, `drop_producer`, `drop_branch`, `drop_rule`, `drop_declarations`, `symbol`, `drop_type_declarations`, `drop_on_error_reduce_declarations`, `add_attribute` .... Nested modules or functor boundaries include `S`, `T`. Direct opened dependencies include `Stdcompat`.

## Control Flow

Control flows through helper definitions such as `value`, `drop_parameter`, `drop_producer`, `drop_branch`, `drop_rule`, `drop_declarations`, with later definitions composing earlier transformations. Where functors or interpreter modules appear, runtime behavior depends on parser state or external module arguments.

## Dependencies

The module directly depends on opened modules `Stdcompat`.

## Integration Points

It integrates with the Menhir compilation pipeline or runtime support library through the interfaces referenced here.

## Risks

Most risks are semantic: parser state handling, AST invariants, or witness/graph assumptions can be broken without obvious syntax failures.

## Test/Build Signals

Build confidence comes from OCaml compilation against the declared interface and from grammar-processing paths that exercise this module.
