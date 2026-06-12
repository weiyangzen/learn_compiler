# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-visitable.h

## Purpose
This header defines the minimal visitable contract used across HIR nodes that participate in full-tree traversal.

## Important APIs/Data Structures
`FullVisitable` is a single-method interface exposing `accept_vis(HIRFullVisitor&)`.
The file also forward-declares the specialized visitor classes `HIRFullVisitor`, `HIRTraitItemVisitor`, `HIRImplVisitor`, `HIRStmtVisitor`, `HIRExpressionVisitor`, `HIRTypeVisitor`, and `HIRPatternVisitor`.

## Control Flow
Control flow is entirely inversion-of-control based: concrete HIR nodes implement `accept_vis`, and visitors drive traversal by calling those hooks. This file supplies the common anchor that allows unrelated node categories to share the full visitor surface.

## Dependencies
There are no heavy includes; the file uses forward declarations only, keeping compile-time coupling low.

## Integration Points
Abstract bases such as `Pattern`, `Type`, and `Stmt` derive from `FullVisitable`.
`HIRFullVisitor` in `rust-hir-visitor.h` depends on every `FullVisitable` node honoring this contract for full-tree traversal.
The forward declarations let headers reference specialized visitor types without creating deep include cycles.

## Risks
The interface is intentionally tiny, so correctness depends entirely on each concrete node dispatching to the right visitor overload.
Because only the full visitor is part of the shared base, specialized visitor support must be added separately on relevant subclasses, which creates room for inconsistency.

## Test/Build Signals
There are no local tests. The primary build signal is that all visitable node classes compile with consistent `accept_vis` signatures against the visitor declarations.
