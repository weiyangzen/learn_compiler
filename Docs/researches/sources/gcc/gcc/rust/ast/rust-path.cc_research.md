# Research: sources/gcc/gcc/rust/ast/rust-path.cc

## Purpose
`rust-path.cc` provides the concrete behavior for the path-related AST declarations in `rust-path.h`. Its implementations are mostly stringification, visitor dispatch, simple-path conversion, and a few semantic bridge helpers that reinterpret ambiguous or richer path forms into simpler AST shapes.

## Important APIs/data structures
- `GenericArgs::as_string()` renders lifetimes, generic args, and bindings in sequence.
- `GenericArg::disambiguate_to_const()` and `disambiguate_to_type()` are the main semantic helpers for the parser’s deliberately ambiguous const-vs-type generic arguments.
- `Path::as_string()`, `Path::convert_to_simple_path()`, `TypePath::as_string()`, `TypePath::as_simple_path()`, and `TypePath::make_debug_string()` are the core formatting and normalization routines.
- `TypePath::to_trait_bound(bool in_parens)` bridges a parsed type path into a `TraitBound` when parser context allows that reinterpretation.
- `TypePathFunction::as_string()`, `QualifiedPathInExpression::as_string()`, and `QualifiedPathInType::as_string()` cover the more specialized path syntaxes.
- `accept_vis()` methods for path-related node types connect these declarations to the AST visitor framework.

## Control flow
- Most functions are straight-line renderers that iterate vectors and join components with separators.
- `GenericArg::disambiguate_to_const()` wraps an ambiguous identifier path in an `IdentifierExpr`; `disambiguate_to_type()` wraps it in a single-segment `TypePath`. The parser therefore defers meaning until a later pass can choose one branch.
- `Path::convert_to_simple_path()` and `TypePath::as_simple_path()` validate each segment before conversion. If a segment is erroneous, generic, non-ident-only, or `Self` in the type-path case, the function returns an empty `SimplePath` instead of a partially converted one.
- `TypePath::to_trait_bound()` explicitly refuses conversion when the original syntax was parenthesized, preserving parser intent for `(TypePath)` as a parenthesized type.
- Visitor methods are one-line dispatch points into `ASTVisitor::visit`.

## Dependencies
- The implementation includes the full AST, diagnostics, visitor, macro, session-manager, lexer, parser, and operator headers.
- It relies on types declared in `rust-path.h` plus expression and trait-bound types from the wider AST.
- Assertions use `rust_assert` and `rust_unreachable`, so the file assumes upstream construction invariants remain valid.

## Integration points
- Parser and resolver stages depend on the generic-argument disambiguation helpers to postpone and later settle syntax ambiguity.
- Import resolution, attribute parsing, cfg checks, and name resolution all benefit from `SimplePath` conversion helpers.
- Trait parsing/lowering depends on `TypePath::to_trait_bound()` when converting syntax that can legally denote a bound.
- Debugging and diagnostics can consume `make_debug_string()` and `as_string()` outputs.

## Risks
- `Path::as_string()` and `TypePath::as_string()` append `::` eagerly and then erase the final separator; that assumes non-empty validated segment lists and would be unsafe on malformed empty inputs without current guards.
- `convert_to_simple_path()` uses a location hack (`locus - 2`) to synthesize the opening `::` location; comments already flag this as probably inaccurate.
- `disambiguate_to_const()` fabricates an `IdentifierExpr` without outer attributes, which is pragmatic but may miss syntax detail if later passes start caring about preserved trivia there.
- The “return empty path on unsupported segment” pattern suppresses detail about why conversion failed, which may complicate diagnostics or downstream debugging.

## Test/build signals
- This file is implementation code, so it exercises cross-header compatibility directly at compile time.
- Useful regression targets are ambiguous generic arguments (`Foo<N>`), simple-path conversion failures on generic segments, trait-bound conversion with and without parentheses, and formatting of qualified/function path forms.
- Visitor coverage is shallow here; build success confirms signatures, but semantic tests are needed to validate conversion behavior.
