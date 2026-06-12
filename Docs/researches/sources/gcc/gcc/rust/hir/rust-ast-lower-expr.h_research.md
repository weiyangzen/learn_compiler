# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-expr.h

## Purpose
This header declares the AST-to-HIR lowerers specific to expression syntax and path forms in expression position.

## Important APIs/Data Structures
`ASTLowerPathInExpression` and `ASTLowerQualPathInExpression` provide focused translators for simple and qualified expression paths. `ASTLoweringExpr` is the main expression visitor and exposes `translate(AST::Expr&, bool*)`. It declares overrides for a large cross-section of Rust expressions plus builtin macro nodes like `AST::FormatArgs` and `AST::OffsetOf`. Internal state tracks the lowered expression, lowered array-element helper, and whether control flow terminates.

## Control Flow
The class design uses short-lived translator objects created by static `translate` methods. Path-specific lowerers isolate path construction, while the main expression lowerer dispatches by AST node type and either lowers directly or hands off block-like nodes to the block lowering classes.

## Dependencies
The header depends on the lowering base plus AST and expression declarations.

## Integration Points
All higher-level lowerers that need HIR expressions use this interface. The header also documents that builtin macro AST nodes can already appear during lowering, which ties expression lowering to earlier macro-expansion/desugaring phases.

## Risks
Because the visitor list is broad, new expression AST nodes require explicit additions here or they will fall back to base behavior. The optional termination out-parameter is part of the contract for callers that care about block tail semantics.

## Test/Build Signals
Compile coverage for every expression family effectively validates this header. Unsupported or newly added AST nodes usually manifest as fatal lowering errors if the declaration/implementation pair gets out of sync.
