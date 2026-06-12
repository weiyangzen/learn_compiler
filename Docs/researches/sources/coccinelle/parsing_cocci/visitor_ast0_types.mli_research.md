# Research: sources/coccinelle/parsing_cocci/visitor_ast0_types.mli

## Purpose
Publishes the type-level contract for generic AST0 visitors. It is the stable interface that other modules compile against when constructing or consuming visitor records.

## Important APIs/Data Structures
Exports the same core aliases and records found in the implementation: `inout`, `all_functions`, `combiner_rec_functions`, `combiner_functions`, `rebuilder_rec_functions`, `rebuilder_functions`, and the combined combiner-rebuilder forms. The interface also fixes exact field names such as `combiner_rec_expression`, `rebuilder_rec_statement`, and `combiner_rebuilder_topfn`.

## Control Flow
No executable flow is present; instead, the file constrains how recursive control must be represented. Callers rely on these record shapes to invoke traversal entry points and plug custom handlers into builder functions from `visitor_ast0`.

## Dependencies
Depends on `Ast_cocci` and `Ast0_cocci` types throughout the exported signatures.

## Integration Points
Serves as the compilation boundary between `visitor_ast0.ml` and all consumers. It is also the place where AST0 traversal coverage can be audited from the outside.

## Risks
Large record signatures are easy to desynchronize from implementation or from future AST additions. Because the interface is explicit, any churn here will ripple through a broad set of downstream modules.

## Test/Build Signals
The strongest signal is successful interface checking across the OCaml build. Consumers that instantiate all three visitor styles indirectly validate that the declared types remain practical and coherent.
