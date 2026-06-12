# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-pattern.h

## Purpose
This header declares the dedicated lowerer for AST patterns.

## Important APIs/Data Structures
`ASTLoweringPattern` exposes `translate(AST::Pattern&, bool is_let_top_level=false)` and visitors for the major pattern families: identifier, path, struct, tuple-struct, wildcard, tuple, literal, range, grouped, reference, slice, and alternative patterns. Internal state stores the lowered `HIR::Pattern*` and whether the current lowering context is a top-level `let`.

## Control Flow
The `is_let_top_level` flag is the key control signal: it lets the implementation preserve context-sensitive diagnostics for or-patterns while still reusing the same lowering visitor recursively.

## Dependencies
The header depends only on the shared lowering base.

## Integration Points
Statement, item, impl-item, and expression-with-pattern code paths call this class whenever a HIR pattern is needed from AST.

## Risks
Pattern lowering is context sensitive in a way most other lowerers are not. Callers that fail to set `is_let_top_level` correctly would change diagnostics rather than the resulting HIR shape, which can be subtle to notice.

## Test/Build Signals
`let` binding tests and general pattern-lowering tests validate this interface. New pattern AST kinds would require explicit additions here.
