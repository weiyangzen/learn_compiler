# Research: sources/gcc/gcc/rust/expand/rust-token-tree-desugar.h

## Purpose
This header declares a dedicated AST visitor for preprocessing macro token trees before they are reparsed.

## Important APIs/Data Structures
`AST::TokenTreeDesugar` derives from `DefaultASTVisitor`, keeps a `desugared` vector of rebuilt `TokenTree` nodes, exposes `go(DelimTokenTree&)`, and provides two `append` helpers plus a `visit(Token&)` override.

## Control Flow
The visitor contract is rebuild-oriented rather than in-place editing: `go` traverses the input token tree, each visit appends one or more rewritten nodes, and the method returns a fresh `DelimTokenTree`.

## Dependencies
It depends on `rust-ast-visitor.h`, `rust-system.h`, and `rust-ast.h` for visitor mechanics and token-tree types.

## Integration Points
The macro expander uses this class immediately before matcher evaluation. It is intentionally scoped to token-tree preprocessing rather than general AST rewriting.

## Risks
Because this is a visitor over token trees, any missed token kinds simply fall back to default behavior. The current design is safe for small rewrites but could become harder to maintain if many syntax desugarings accumulate here.

## Test/Build Signals
The header’s comment explicitly documents the doc-comment transformation goal, so tests that exercise `///` and `//!` inside macro inputs are the key behavioral checks.
