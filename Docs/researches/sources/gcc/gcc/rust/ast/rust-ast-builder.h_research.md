# Research: sources/gcc/gcc/rust/ast/rust-ast-builder.h

## Purpose
`rust-ast-builder.h` declares a convenience `Rust::AST::Builder` for synthesizing Rust AST nodes from a single source location. It is aimed at generated AST construction rather than parsing, especially for macro expansion and derive-style code generation, and wraps many repetitive node-construction patterns behind compact helpers.

## Important APIs/data structures
The file exposes three small `vec(...)` templates that build `std::vector<std::unique_ptr<T>>` from one to three owned nodes, plus `ptrify(T)` for wrapping a value in `std::unique_ptr<T>`. The main API is `class Builder`, which stores `location_t loc` and declares helpers for:
- expressions and statements: `statementify`, `literal_string`, `literal_bool`, `identifier`, `tuple`, `ref`, `deref`, `comparison_expr`, `boolean_operation`, `block`, `return_expr`, `call`, `array`, `match`, `loop`, `field_access`
- patterns and parameters: `identifier_pattern`, `wildcard`, `ref_pattern`, `self_ref_param`, `function_param`, `struct_pattern_ident_pattern`
- paths and types: `path_segment`, `type_path_segment`, `single_type_path`, `type_path`, `reference_type`, `path_in_expression`, `variant_path`, `qualified_path_in_expression`
- items and generics: `function`, `struct_struct`, `trait_impl`, `generic_type_param`, `new_lifetime_param`, `new_const_param`, `new_type_param`, `new_generic_args`
- derive-oriented utility: `discriminant_value`

## Control flow
This header is mostly declarative: callers instantiate `Builder(loc)` and then compose AST fragments through small factory methods. Ownership is consistently transferred with `std::unique_ptr`, so control flow is builder-driven composition rather than mutation of existing nodes. The only implemented logic in this file is the small vector/pointer helpers; actual node assembly lives behind the method declarations.

## Dependencies
Direct includes are `rust-ast-full.h`, `rust-expr.h`, `rust-ast.h`, `rust-item.h`, `rust-operators.h`, and `<initializer_list>`. The declared API depends on many AST domain types such as `Expr`, `Stmt`, `Pattern`, `Type`, `Param`, `Function`, `TypePath`, `PathExprSegment`, `GenericArgs`, `WhereClause`, `Visibility`, and `LangItem::Kind`.

## Integration points
The builder sits above the core AST model and is designed to feed any subsystem that needs to generate AST programmatically instead of parsing source text. The TODO about macro expansion and the `discriminant_value_path` constant show clear integration with builtin derive and macro-transcription workflows. Because it returns normal AST node types, its output plugs directly into visitors, collectors, dumpers, and later semantic passes.

## Risks
The header pulls in the full AST umbrella, so it increases compile-time coupling. Its API surface is broad and strongly tied to concrete AST class names, which means AST refactors tend to ripple here. The builder centralizes node creation around one stored location, which is convenient for synthetic code but can blur precise source provenance if a caller overuses one `loc`. The TODO around macro expansion also signals that some intended integration is not yet completed.

## Test/build signals
This file is header-only from the caller perspective and protected by `AST_BUILDER_H`. It has no local tests or assertions beyond the tiny helper templates, so build confidence mainly comes from downstream code compiling against the declared signatures and from runtime use in AST-generating code paths.
