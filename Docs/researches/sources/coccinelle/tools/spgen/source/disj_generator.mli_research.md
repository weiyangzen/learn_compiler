# Research: sources/coccinelle/tools/spgen/source/disj_generator.mli

## Purpose
Describes the specialized API for generating context output from disjunction-containing AST nodes.

## Important APIs/Data Structures
- Handler type aliases (`statement_dots_fn`, `string_fn`, `statement_fn`, `expression_fn`, `ident_fn`, `declaration_fn`, `field_fn`)
- `generate_statement`, `generate_expression`, `generate_ident`, `generate_declaration`, `generate_field`

## Control Flow
The interface emphasizes that these functions accept a disjunction component plus handler callbacks and may update both the primary and auxiliary generated rules inside a `Snapshot`.

## Dependencies
Uses `Ast0_cocci` node types and `Snapshot.t`.

## Integration Points
Acts as the seam between generic visitor traversal and disjunction-aware rule synthesis.

## Risks
Callers must only pass actual disjunction nodes; the implementation intentionally fails otherwise.

## Test/Build Signals
Compilation and regression generation are the practical validation points.
