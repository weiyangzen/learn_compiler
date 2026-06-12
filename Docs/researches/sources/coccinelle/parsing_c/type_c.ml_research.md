# Research: sources/coccinelle/parsing_c/type_c.ml

## Purpose
`type_c.ml` provides foundational type utilities for the parsing/type-annotation stack. It defines normalized type aliases, constructs synthetic type infos, computes simple arithmetic least-upper-bound results, resolves struct fields, and synthesizes function types for macro calls.

## Important APIs/data structures
- Type aliases:
  - `finalType`
  - `completed_and_simplified`
  - `completed_typedef`
  - `removed_typedef`
- Synthetic builders/constants:
  - `mk_fulltype`
  - `int_type`
  - `ptr_diff_type`
  - `make_info`
  - `make_exp_type`
  - `make_info_def`
  - `noTypeHere`
- Type queries/transforms:
  - `is_completed_and_simplified`
  - `structdef_to_struct_name`
  - `do_with_type`
  - `get_opt_type`
  - `function_pointer_type_opt`
- Typing helpers:
  - `fake_function_type`
  - `lub`
  - `type_field`
- Placeholder APIs:
  - `is_completed_typedef_fullType`
  - `is_removed_typedef_fullType`
  - `remove_typedef`
  - these currently raise `Todo`.

## Control flow
- The module first establishes baseline synthetic types (`int_type`, `ptr_diff_type`) using fake token info and empty token annotations/comments.
- `is_completed_and_simplified` recursively checks whether a type is normalized enough for downstream pattern matching, rejecting unresolved named types and wrapper forms like `ParenType`.
- `do_with_type` and `get_opt_type` bridge from `Ast_c.exp_info` to usable optional `fullType` values while treating `NoType` specially.
- `structdef_to_struct_name` folds a full struct/union definition into a `StructUnionName` form when possible.
- `fake_function_type` attempts to synthesize a function type from a return type and concrete argument expression types, mainly for macro-as-function situations.
- `lub` applies simplified ANSI-C-inspired promotion rules for arithmetic and pointer arithmetic, returning expression annotation payloads rather than bare types.
- `type_field` traverses struct/union field declarations recursively, including nested anonymous structs/unions, to locate a named field type.

## Dependencies
- `Ast_c`
- `Common`
- `Flag_parsing_c` for verbose type logging
- `Token_annot` for fake synthesized type infos
- `Ast_cocci` annotations/comments are embedded in synthetic infos via `mk_fulltype`

## Integration points
- `type_annoter_c.ml` depends heavily on this module for type normalization, expression info construction, arithmetic typing, macro function synthesis, and field lookup.
- Any future semantic/type-checking pass can reuse `get_opt_type`, `do_with_type`, and `lub`.
- `pretty_print_c` can expose type info built using the constructors here when debug output is enabled.

## Risks
- Several advertised normalization APIs still raise `Todo`, so callers must avoid them or accept runtime failure.
- `lub` is intentionally simplified and incomplete relative to full C semantics.
- Synthetic type construction uses fake token info; that is practical for tooling but can obscure provenance.
- `type_field` returns the first hit and only logs on multi-hit cases, so ambiguous anonymous-field layouts are not modeled rigorously.

## Test/build signals
- No standalone tests are defined here.
- Indirect runtime signal comes through `type_annoter_c` and the `--type-c` harness path in `test_parsing_c.ml`.
- Compilation strongly validates coupling to `Ast_c` type constructors because most functions pattern-match over the full type representation.
