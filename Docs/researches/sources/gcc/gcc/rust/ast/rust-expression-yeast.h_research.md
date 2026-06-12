# Research: sources/gcc/gcc/rust/ast/rust-expression-yeast.h

## Purpose

This header declares `Rust::AST::ExpressionYeast`, a pointer-based AST rewrite visitor responsible for post-parse expression desugaring. Its scope is intentionally narrow: it walks a crate and rewrites expression nodes in place for constructs such as try blocks, `?` error propagation, and loop forms that have dedicated desugar passes.

## Important APIs/Data Structures

- `class ExpressionYeast : public AST::PointerVisitor`
  Exposes the pass as a specialized pointer visitor that can replace owned expression nodes in place.
- `void go(AST::Crate &)`
  Entry point for running the pass over an entire crate.
- `void reseat(std::unique_ptr<Expr> &expr) override`
  Core hook inherited from `PointerVisitor`; this is where expression replacements are expected to happen.
- `void dispatch_loops(std::unique_ptr<Expr> &loop_expr)`
  Helper that centralizes loop-specific dispatch after the expression has already been identified as `Expr::Kind::Loop`.

The type depends on `std::unique_ptr<Expr>` ownership semantics and on the `Expr` hierarchy declared elsewhere. Because it inherits `PointerVisitor`, the pass is structured around mutating pointer slots instead of returning rewritten nodes.

## Control Flow

The control flow implied by the declaration is:

1. Client code constructs `ExpressionYeast`.
2. `go(crate)` starts traversal at the crate root.
3. During traversal, `reseat(expr)` is invoked for each expression-owning slot.
4. `reseat` decides whether the current node needs desugaring and can replace the pointed-to node before continuing traversal.
5. Loop nodes use `dispatch_loops` to route to loop-specific transforms instead of embedding loop-kind branching directly in all callers.

This separation suggests a two-level dispatch model: generic pointer traversal from `PointerVisitor`, then targeted expression-kind rewriting in `ExpressionYeast`.

## Dependencies

- `rust-ast-pointer-visitor.h`
  Supplies the base class and the reseating traversal contract.
- `rust-ast.h`
  Provides `AST::Crate` and shared AST declarations.
- `rust-desugar-question-mark.h`
  Makes the `?` desugar reachable from the header-visible type.

The header also imports `PointerVisitor::reseat` and `PointerVisitor::visit` into scope with `using` declarations so the subclass can override and still access base traversal operations.

## Integration Points

- Upstream integration is at the crate AST level through `go(AST::Crate &)`.
- Downstream integration happens through `std::unique_ptr<Expr>` replacement, so any later AST consumer sees only the desugared form.
- The loop helper implies coordination with loop node kinds from `rust-expr.h` and with separate desugar implementations for specific loop families.

This header defines the orchestration point, not the rewrite logic itself; the actual transformations are delegated to other desugar components.

## Risks

- The header exposes only expression-level reseating, so correctness depends heavily on `PointerVisitor` reaching every relevant expression ownership slot.
- `dispatch_loops` is the only loop-specific helper declared here; adding new loop desugars later requires remembering to extend this dispatch surface.
- The header includes `rust-desugar-question-mark.h` directly even though the class only declares behavior. That increases compile coupling for a thin interface header.

## Test/Build Signals

- The pass is isolated behind a single entry point and an override hook, which makes it suitable for focused AST rewrite tests that assert node kinds before and after `go(crate)`.
- There are no local assertions, diagnostics, or feature flags in this header; validation relies on compile-time interface consistency with `PointerVisitor`, `Expr`, and desugar helpers.
- Because the class mutates `unique_ptr` ownership in place, build breakage is likely if any desugar helper changes its `go(...)` signature or if `PointerVisitor` changes its reseat contract.
