# Research: sources/coccinelle/parsing_c/type_c.mli

## Purpose
`type_c.mli` defines the public helper API for manipulating and querying `Ast_c` types during semantic annotation.

## Important APIs/data structures
- Exported type aliases: `finalType`, `completed_and_simplified`, `completed_typedef`, `removed_typedef`
- Lookup helper: `type_field`
- Typing helper: `lub`
- Type normalization/helper exports: `structdef_to_struct_name`, `fake_function_type`
- Expression info builders: `make_info_def`, `make_info`, `noTypeHere`
- Expression-type adapters: `do_with_type`, `get_opt_type`

## Control flow
- The interface has no runtime logic.
- The grouping of values reflects three responsibilities:
  - type lookup and normalization;
  - arithmetic/function typing helpers;
  - conversion between `fullType` values and `Ast_c.exp_info`.

## Dependencies
- `Ast_c`

## Integration points
- This interface is the public contract consumed directly by `type_annoter_c.ml`.
- It also offers reusable helpers for any code that needs to inspect expression type annotations or derive field/function types from existing AST metadata.

## Risks
- The interface exposes simplified semantic helpers like `lub`, which may be mistaken for a complete C type system if used outside the intended annotation pass.
- Several normalization concepts are represented only as aliases of `Ast_c.fullType`, so the type system does not enforce stronger invariants.

## Test/build signals
- Signature checking against `type_c.ml` is the direct build signal.
- Indirect runtime validation comes from the type-annotation pipeline and its test harness.
