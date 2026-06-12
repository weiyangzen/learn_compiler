# Research: sources/gcc/gcc/rust/expand/rust-expand-visitor.h

## Purpose
Declares the main macro-expansion visitor and documents the expansion responsibilities for expressions, types, patterns, item containers, statement containers, and attribute-driven rewrites.

## Important APIs/Data Structures
- `bool is_builtin(AST::Attribute&)`.
- `class ExpandVisitor : public AST::PointerVisitor`.
- Pointer reseat overrides for `Expr`, `Type`, `TypeNoBounds`, and `Pattern`.
- `maybe_expand_expr/type/pattern`.
- `expand_struct_fields`, `expand_tuple_fields`, `expand_function_params`, `expand_generic_args`, `expand_qualified_path_type`, `expand_closure_params`, `expand_where_clause`.
- `expand_macro_children(...)`: templated vector-rewrite helper.
- `expand_inner_items` and `expand_inner_stmts`.
- `MacroExpander &expander` and `NodeId macro_invoc_expect_id`.

## Control Flow
The header establishes the pass architecture: recurse through the AST with pointer-aware visitation, push context when expanding a position-sensitive macro, and rewrite vectors/owned pointers in place using fragment extractors. It also distinguishes contexts that may erase stripped nodes from those that only rewrite inner types or expressions.

## Dependencies
- `rust-ast-pointer-visitor.h`, `rust-ast-visitor.h`, `rust-item.h`, `rust-macro-expand.h`, `rust-proc-macro.h`.

## Integration Points
- Sits between the parser-produced AST and later semantic phases.
- Connects the generic visitor framework with `MacroExpander` and all builtin/procedural macro producers.

## Risks
- The class surface is large and manually enumerates many node overrides, making it easy to miss future AST additions.
- Templated `visit(std::unique_ptr<...>&)` overloads and pointer reseating require exact overload resolution; subtle type mismatches could bypass expansion.

## Test/Build Signals
No direct tests here. Correct operation is reflected by successful in-place pointer reseating and fragment insertion across all supported AST containers.
