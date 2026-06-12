# Research: sources/coccinelle/parsing_cocci/type_cocci.mli

## Purpose
`type_cocci.mli` defines a simplified internal type language used by the parsing pipeline to reason about Coccinelle types, metavariable bindings, and compatibility checks without depending on the full surface syntax of `Ast0_cocci`.

## Important APIs/data structures
- Core sum types:
  - `typeC` models qualified/base/pointer/function/array/decimal/enum/struct/type-name/meta/unknown forms.
  - `name` distinguishes absent names, concrete names, numeric names, and metavariable names.
  - `baseType`, `structUnion`, `sign`, `const_vol`, `keep_binding`, and `inherited` capture key type attributes.
- `meta_name = string * string` mirrors `Ast_cocci.meta_name`.
- Exported functions:
  - `typeC : typeC -> unit` is a printer/debugging hook.
  - `compatible : typeC -> typeC option -> bool` checks compatibility with possible unknowns.
  - `meta_names : typeC -> meta_name list` extracts referenced type metavariables.

## Control flow
- This is a type-definition interface only; operational control flow lives in its implementation and in consumers such as `type_infer.ml` and `unitary_ast0.ml`.

## Dependencies
- The module depends on `Ast_cocci.meta_name` conceptually but re-encodes it as `string * string`.
- It is designed to be consumed by type inference and metavariable analysis rather than by parsing directly.

## Integration points
- `type_infer.ml` uses related type information when annotating expressions and declarations.
- `unitary_ast0.ml` calls `Ast0.meta_names_of_typeC` on AST0 types; this interface documents the simplified parallel type universe that other semantic utilities can use.
- `unify_ast.mli` exposes compatibility helpers at the AST/AST0 level that are conceptually aligned with the `compatible` function here.

## Risks
- The simplified type language intentionally drops some source details, which can make compatibility checks conservative.
- `Unknown` is central to flexibility but can hide mismatches if overused.
- The comment on `keep_binding` shows semantic meaning is spread across later matching logic, so misuse of these constructors can have non-local effects.

## Test/build signals
- This interface is a strong build signal because many semantic modules depend on these type constructors.
- Behavioral validation is indirect through type inference, unification, and matching behavior.
