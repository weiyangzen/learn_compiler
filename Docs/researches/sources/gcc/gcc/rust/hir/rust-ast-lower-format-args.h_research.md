# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-format-args.h

## Purpose
This header declares a future dedicated lowerer for `AST::FormatArgs` builtin nodes.

## Important APIs/Data Structures
`FormatArgsLowering` currently exposes only a constructor and `HIR::Expr *go(AST::FormatArgs &fmt)`. It carries no state and no helper methods yet.

## Control Flow
The design implies a one-shot translator object similar to other lowerers, but the current interface is skeletal and not yet integrated into the active lowering pipeline.

## Dependencies
It includes AST and HIR forward declarations only, keeping the interface light.

## Integration Points
The header is positioned to separate `format_args!()` lowering from generic expression lowering once builtin macro nodes are handled directly in HIR lowering.

## Risks
The empty class shape means future implementation details are unconstrained, and callers cannot infer any guarantees beyond the existence of the entry point. Until implemented, it is effectively dead API surface.

## Test/Build Signals
There are no direct behavioral signals yet beyond successful compilation. Future adoption would need dedicated tests for format-string flattening and constant inlining mentioned in the `.cc` comments.
