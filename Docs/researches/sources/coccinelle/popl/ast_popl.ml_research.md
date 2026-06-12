# Research: sources/coccinelle/popl/ast_popl.ml

## Purpose
Defines the compact intermediate AST used by the `popl` pipeline before conversion into CTL formulas. The representation captures sequences, alternatives, dots regions, and existential quantification over meta variables.

## Important APIs/Data Structures
Core types are `sequence`, `element`, and `dots`. `sequence` chains `Seq`, `Empty`, and `SExists`; `element` holds `Term`, `Or`, `DInfo`, and `EExists`; `dots` models `Dots`, nested sequences, `When` guards, and quantified dots with `DExists`.

## Control Flow
There is no executable logic here. Control is expressed structurally through recursive variants that later modules traverse, annotate, quantify, pretty-print, or translate to CTL.

## Dependencies
Uses `Ast_cocci.rule_elem` and `Ast_cocci.meta_name` in the AST definition.

## Integration Points
Consumed directly by `asttopopl`, `insert_befaft`, `insert_quantifiers`, `pretty_print_popl`, and `popltoctl`. It is the shared contract for the whole `popl` subpipeline.

## Risks
The representation is intentionally minimal and assumes downstream passes understand invariants such as where existential nodes may appear. If those invariants change, later passes use `failwith "not possible"` rather than recovering.

## Test/Build Signals
Compilation and downstream pattern matches are the main signal. Breakage will appear when translators or printers become non-exhaustive after AST changes.
