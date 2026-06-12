# Research: sources/gcc/gcc/rust/ast/rust-ast-builder.cc

## Purpose
`rust-ast-builder.cc` implements helper constructors for the GCC Rust frontend's AST `Builder`. It provides a compact API for synthesizing expressions, statements, types, generics, patterns, items, and impl fragments while preserving source locations and frontend-specific AST invariants.

## Important APIs/Data Structures
- The file is entirely methods on `Rust::AST::Builder`, a thin object that stamps newly created nodes with the builder's `loc`.
- Expression/statement construction helpers include `statementify`, `literal_string`, `literal_bool`, `call`, `array`, `identifier`, `tuple_idx`, `tuple`, `block`, `return_expr`, `let`, `ref`, `deref`, `comparison_expr`, `boolean_operation`, `field_access`, `match`, `match_case`, and `loop`.
- Type/path helpers include `path_segment`, `type_path_segment`, `type_path_segment_generic`, `single_type_path`, `single_generic_type_path`, `type_path`, `reference_type`, `path_in_expression`, `variant_path`, `qualified_path_in_expression`, and `lang_item_path`.
- Item/declaration helpers include `function_param`, `fn_qualifiers`, `function`, `struct_struct`, `trait_bound`, `trait_impl`, `generic_type_param`, and `discriminant_value`.
- Cloning/reconstruction helpers `new_lifetime_param`, `new_const_param`, `new_type_param`, `new_lifetime`, and `new_generic_args` rebuild AST generic metadata from existing frontend AST nodes.
- The implementation heavily uses AST node classes such as `LiteralExpr`, `CallExpr`, `ArrayExpr`, `QualifiedPathInExpression`, `IdentifierExpr`, `Function`, `TypePath`, `ReferenceType`, `BlockExpr`, `LetStmt`, `BorrowExpr`, `StructExprStructFields`, `MatchExpr`, `TraitImpl`, `TypeParam`, `LifetimeParam`, and `GenericArgs`.

## Control Flow
- Most builder methods are one-step factories: they gather constructor arguments, wrap values in vectors or optional containers when necessary, then return `std::unique_ptr` to the newly allocated AST node.
- Overloads collapse into shared implementations. Examples:
  - `call(path, arg)` allocates a one-element argument vector and delegates to `call(path, args)`.
  - `qualified_path_in_expression(..., segment)` wraps the segment in a one-element collection and delegates to the vector-taking overload.
  - Several `block` overloads normalize optional statements/tail expressions before calling the full `block(stmts, tail_expr)` builder.
  - `match_case(pattern, expr)` delegates through `match_arm`.
- `discriminant_value` is a small semantic helper rather than a raw constructor: it builds a path to `core::intrinsics::discriminant_value`, wraps it with `ptrify`, and emits a `let` statement binding the call result.
- `new_type_param` is the most involved routine. It reconstructs a `TypeParam` by copying location/attrs/type/default state, appending extra bounds, then iterating each existing bound:
  - Trait bounds are deep-copied by reconstructing `for<...>` lifetimes and cloning each `TypePathSegment`, including nested generic arguments via `new_generic_args`.
  - Lifetime bounds are re-emitted as new `Lifetime` nodes.
  - `FUNCTION` type-path segments are explicitly unsupported and hit `rust_unreachable()`.
- `new_generic_args` similarly rebuilds lifetime, binding, type, ambiguous-path, and const generic arguments; const generics currently use `clone_expr()` with an inline FIXME noting that `reconstruct()` would be preferable.

## Dependencies
- Includes frontend headers `rust-ast-builder.h`, `rust-ast.h`, `rust-common.h`, `rust-expr.h`, `rust-keyword-values.h`, `rust-path.h`, `rust-item.h`, `rust-pattern.h`, `rust-system.h`, `rust-token.h`, and `optional.h`.
- Uses Rust frontend enums and helper types such as `Literal::LitType`, `PrimitiveCoreType`, `Values::Keywords`, `LangItem::Kind`, `FunctionQualifiers`, `WhereClause`, `Visibility`, `Lifetime`, `TypeParamBound`, `GenericArg`, and `GenericArgsBinding`.
- Uses C++ ownership primitives pervasively: `std::unique_ptr`, `std::vector`, and `tl::optional`.

## Integration Points
- Parser, macro expansion, derive-like code generation, or desugaring layers can use `Builder` to create AST fragments without spelling raw constructors repeatedly.
- The cloning-style helpers integrate with existing AST nodes by calling methods like `reconstruct()`, `clone_expr()`, `get_segments()`, `get_type_param_bounds()`, and `get_lifetime_bounds()`.
- `LangItem::Kind` overloads connect this builder to Rust core language items and intrinsic paths.

## Risks
- The file is mostly mechanical constructor glue, but it hardcodes many AST constructor signatures. Any AST class constructor churn will require synchronized edits here.
- `new_type_param` explicitly treats function type-path segments as unreachable, so new frontend features that surface such bounds through this path will fail hard.
- `new_generic_args` contains a FIXME for const generic reconstruction, signaling potential semantic mismatch between cloning expressions and rebuilding canonical AST.
- The file includes `rust-path.h` twice; harmless, but it indicates low-friction header hygiene rather than deliberate dependency minimization.

## Test/Build Signals
- The file is compiled as part of the GCC Rust frontend, so signature drift in AST constructors or helper types will surface at build time.
- Runtime confidence comes from parser/desugaring/frontend tests that synthesize functions, structs, trait impls, generics, and match expressions through `Builder`.
- Explicit `rust_unreachable()` marks unsupported paths, providing fail-fast diagnostics in checked or debug configurations when assumptions are violated.
