# Research: sources/gcc/gcc/rust/ast/rust-desugar-apit.h

## Purpose
`rust-desugar-apit.h` declares the AST visitor pass that desugars argument-position `impl Trait` syntax in function signatures.

## Important APIs/Data Structures
The only public type is `AST::DesugarApit`, a `DefaultASTVisitor` subclass. It exposes a constructor and a `go(AST::Crate &)` entrypoint for whole-crate traversal. Its only override is `visit(AST::Function &)`, which localizes the transformation to function signatures.

## Control Flow
Callers run `go(crate)`, which delegates to `DefaultASTVisitor::visit(crate)`. The visitor then descends normally until it reaches a function node, where the implementation rewrites parameter types and appends synthesized generics.

The limited override surface is a strong signal that this pass is intentionally narrow: it is not a general type-rewriting pass, only a function-parameter normalization step.

## Dependencies
The header includes `rust-ast-visitor.h` and relies on the AST types available through that visitor framework. It does not expose any of the helper classes used internally by the implementation, keeping the public pass interface small.

## Integration Points
Pipeline code can schedule this pass after parsing and before analyses that expect explicit generic parameters. Because it is a `DefaultASTVisitor`, it fits directly into the existing AST-pass infrastructure used by other normalization stages.

## Risks
The header hides the internal helper machinery, which is good for encapsulation but means behavior changes are easy to miss from the declaration alone. The pass is also mutation-oriented, so callers need to respect ordering with other AST transformations that inspect or cache function signature structure.

## Test/Build Signals
Build signals are mainly visitor signature compatibility and successful linkage to the implementation. Runtime validation should ensure that traversing a crate with functions containing parameter `impl Trait` actually rewrites those signatures and leaves unrelated constructs untouched.
