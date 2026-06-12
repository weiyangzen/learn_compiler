# Research: sources/gcc/gcc/rust/ast/rust-pattern.cc

## Purpose
`rust-pattern.cc` implements behavior for the Rust pattern AST types declared in `rust-pattern.h`. The file is dominated by pretty-printer-style `as_string()` implementations plus visitor dispatch for the many concrete pattern variants supported by the frontend.

## Important APIs/data structures
- `tokenid_to_rangekind(TokenId)` is the only non-method utility; it maps lexer tokens to the AST’s `RangeKind`.
- `LiteralPattern`, `IdentifierPattern`, `RangePatternBoundLiteral`, `RangePattern`, and `ReferencePattern` provide formatting for primitive pattern forms.
- `StructPatternField*`, `StructPatternElements`, `StructPattern`, `TupleStructItems*`, `TupleStructPattern`, `TuplePatternItems*`, `TuplePattern`, `SlicePatternItems*`, `SlicePattern`, `GroupedExpr`, and `AltPattern` implement stringification for aggregate and grouped forms.
- Every concrete node in the file also has a matching `accept_vis(ASTVisitor&)` implementation.

## Control flow
- `tokenid_to_rangekind` is a strict switch over `DOT_DOT_EQ`, `ELLIPSIS`, and `DOT_DOT`; unsupported tokens hit `rust_unreachable()`.
- Most `as_string()` methods are small renderers that branch on flags such as `is_ref`, `is_mut`, `has_rest_pattern`, or on whether lower/upper pattern vectors are empty.
- Aggregate renderers walk owned child collections in order and concatenate each child’s `as_string()` output, preserving parser order.
- Visitor methods are all direct one-line `vis.visit(*this)` bridges; the file intentionally keeps traversal policy in the visitor, not inside AST nodes.

## Dependencies
- The file includes the full AST, diagnostics, visitor definitions, macro support, lexer/parser headers, and operators.
- It depends on types declared in `rust-pattern.h` and on shared helpers like `append_attributes(...)`.
- `TokenId` values originate in the lexer layer, while `ASTVisitor` connects this implementation to all later AST passes.

## Integration points
- Debugging, AST dumps, and diagnostics use these `as_string()` implementations to show parsed pattern structure.
- Parser output depends on `tokenid_to_rangekind()` to normalize range token spelling into AST semantics.
- Visitor-based passes such as name binding, pattern checking, and lowering rely on these `accept_vis()` methods.
- Pattern nodes reference path and macro-related types declared elsewhere, so this file participates in the wider expression/type/path graph through formatting and visitation.

## Risks
- `RangePattern::as_string()` dereferences both bounds unconditionally, so malformed half-open range patterns would violate the file’s assumptions unless prevented earlier.
- Most stringifiers are marked with TODOs about non-linearisable or non-literalisable forms, which signals that dump output is not guaranteed to faithfully encode all richer syntax.
- Formatting is ad hoc and newline-heavy; tests that compare debug strings too literally could become brittle across refactors.
- Visitor methods are boilerplate-heavy, so adding a new pattern type requires updating both header and source consistently or traversal will silently miss the node.

## Test/build signals
- This file contributes executable AST utility code, so compile failures reveal mismatches between declarations and implementations quickly.
- Useful tests include range spelling (`..`, `..=`, `...`), struct/tuple/slice rest patterns, `ref mut` identifier patterns, and grouped/alternation rendering.
- Because logic is mostly formatting and visitor dispatch, runtime regression tests should emphasize AST dumps and visitor reachability rather than algorithmic edge cases.
