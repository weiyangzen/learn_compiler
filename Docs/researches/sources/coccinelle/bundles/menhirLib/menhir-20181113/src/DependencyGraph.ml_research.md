# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/DependencyGraph.ml

## Purpose

This OCaml module builds and prints the grammar dependency graph between nonterminals.

## Important APIs/Data Structures

Important types include `vertex`. Key internal functions or values include `print_dependency_graph`, `forward`, `successors`, `nt1`, `module`, `name`, `iter`, `f`. Direct opened dependencies include `Grammar`.

## Control Flow

Control flows through helper definitions such as `print_dependency_graph`, `forward`, `successors`, `nt1`, `module`, `name`, with later definitions composing earlier transformations.

## Dependencies

The module directly depends on opened modules `Grammar`.

## Integration Points

It integrates with the Menhir compilation pipeline or runtime support library through the interfaces referenced here.

## Risks

Most risks are semantic: parser state handling, AST invariants, or witness/graph assumptions can be broken without obvious syntax failures.

## Test/Build Signals

Build confidence comes from OCaml compilation against the declared interface and from grammar-processing paths that exercise this module.
