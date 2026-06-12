# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-format-args.cc

## Purpose
This file is a placeholder for future HIR-lowering support of `format_args!()` builtin AST nodes.

## Important APIs/Data Structures
It defines `FormatArgsLowering::FormatArgsLowering()` and `FormatArgsLowering::go(AST::FormatArgs&)`, which currently returns `nullptr`.

## Control Flow
There is no real lowering flow yet. The only implemented path is immediate `nullptr` return after comments describing why full lowering has been deferred in favor of ordinary macro expansion.

## Dependencies
The file depends on `rust-ast-full.h` and `rust-hir-full.h` through its header.

## Integration Points
Although the dedicated helper exists, expression lowering currently does not use it; `ASTLoweringExpr::visit(AST::FormatArgs&)` emits a “not implemented yet” diagnostic instead. This file therefore marks an intended future refactor point rather than an active pipeline step.

## Risks
Because the helper returns `nullptr`, any accidental use without a diagnostic guard would create invalid HIR. The comments also contain minor spelling issues, which reinforces that this is scaffolding rather than production lowering logic.

## Test/Build Signals
The main signal is absence of use. Tests around `format_args!()` should currently be routed through macro expansion or produce the explicit unsupported diagnostic from expression lowering, not through this helper.
