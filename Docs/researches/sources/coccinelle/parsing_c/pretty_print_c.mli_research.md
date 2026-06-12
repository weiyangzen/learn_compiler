# Research: sources/coccinelle/parsing_c/pretty_print_c.mli

## Purpose
`pretty_print_c.mli` defines the public surface of the AST pretty printer for C/C++ parsing. It exposes the configurable printer bundle, generator helpers, default printers, and string/debug conversion utilities used by unparsing and diagnostics.

## Important APIs/data structures
- `type type_with_ident`, `type type_with_ident_rest`: helper signatures for printers that must inject an identifier into a type/declarator rendering.
- `type 'a printer = 'a -> unit`: common printer abstraction.
- `type pretty_printers = { ... }`: record containing printers for expressions, operators, arguments, statements, declarations, fields, initializers, parameters, template parameters, types, top-level nodes, string fragments/formats, attributes, flow nodes, and names.
- `mk_pretty_printers`: configurable constructor parameterized by token/spacing/indent callbacks.
- `pp_*_gen`: generator functions for targeted printer construction with custom `pr_elem`/`pr_space` behavior.
- `pp_*_simple`: ready-to-use default printers.
- `debug_info_of_node`, `string_of_expression`, `string_of_ifdef_guard`, `string_of_flow`, `string_of_fullType`: exported diagnostic/stringification helpers.

## Control flow
- The interface itself contains no executable control flow.
- Its structure reveals two use patterns:
  - full printer construction through `mk_pretty_printers`;
  - selective access through small `pp_*_gen` helpers and prebuilt `*_simple` values.
- The presence of `type_with_ident` and `type_with_ident_rest` indicates the implementation separates full declaration printing from subsequent comma-separated declarator tails.

## Dependencies
- `Ast_c`: almost every exported printer targets `Ast_c` nodes or wrapper types.
- `Control_flow_c`: flow-node debug/printer exports depend on control-flow graph node types.

## Integration points
- Downstream modules can build custom printers by supplying alternative output primitives, eg token capture, buffer-based printing, or whitespace normalization.
- Consumers such as unparse/debug tooling can use `*_simple` and `string_of_*` directly without managing printer state.
- The interface anchors implementation obligations for `pretty_print_c.ml`; build failures catch any missing or mismatched exports.

## Risks
- The record is broad and strongly tied to `Ast_c`; AST evolution will require interface churn.
- The API exposes low-level printer callbacks rather than a higher-level document abstraction, so callers must manage spacing/newlines consistently.
- Because the interface does not express invariants about token lists or accepted AST normalization state, misuse is only detected at runtime in the implementation.

## Test/build signals
- This file participates in OCaml interface checking; compiler signature checks are the primary immediate signal.
- Behavior-level validation comes indirectly from parser/unparser test actions in `test_parsing_c.ml` and any callers that rely on `string_of_*` or `pp_*_simple`.
