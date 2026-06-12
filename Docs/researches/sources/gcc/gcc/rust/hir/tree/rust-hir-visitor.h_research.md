# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-visitor.h

## Purpose
This header defines the visitor interface surface for the GCC Rust HIR. It includes the full visitor, a default recursive visitor, a no-op base visitor, and several specialized visitors for narrower node families.

## Important APIs/Data Structures
`HIRFullVisitor` is the exhaustive pure-virtual interface with `visit(...)` overloads for lifetimes, paths, expressions, items, patterns, statements, trait bounds, and types.
`DefaultHIRVisitor` derives from `HIRFullVisitor`, funnels every public `visit` overload into a protected `walk` overload, and adds reusable helpers for attributes, generic args, where clauses, parameters, path segments, and match arms.
`HIRFullVisitorBase` provides an all-no-op implementation of `HIRFullVisitor` for clients that only care about a small subset of nodes.
Specialized interfaces include `HIRExternalItemVisitor`, `HIRTraitItemVisitor`, `HIRVisItemVisitor`, `HIRImplVisitor`, `HIRTypeVisitor`, `HIRStmtVisitor`, `HIRExpressionVisitor`, and `HIRPatternVisitor`.

## Control Flow
The header establishes a standard double-dispatch flow: nodes call the appropriate `visit` overload on a visitor, and `DefaultHIRVisitor` immediately forwards to `walk` for recursive descent. This split lets subclasses override either the externally visible `visit` behavior or rely on a stable internal recursion scheme.
Template helpers `visit_outer_attrs` and `visit_inner_attrs` centralize attribute traversal across node categories that expose those APIs.

## Dependencies
The file includes `rust-hir-full-decls.h` for the full node forward declaration set and `rust-ast.h` for attribute and inline-assembly-related AST types used by visitor helpers.

## Integration Points
Every visitable node in the listed subset depends on the signatures defined here to compile its `accept_vis` methods.
`DefaultHIRVisitor` is the main integration layer between node storage headers and traversal code in `rust-hir-visitor.cc`.
The specialized visitor interfaces are used by abstract node categories such as `Stmt`, `Type`, `Pattern`, and expression nodes that expose narrower `accept_vis` overloads.

## Risks
This file is highly coupled to the full HIR node inventory. Any node addition or signature change must be mirrored here and in implementation files.
`HIRStmtVisitor` includes several item and type-path-related visits in addition to statements, which reflects existing frontend usage but makes the interface broader and less intuitive than its name suggests.
The large overload set raises maintenance risk: missing one overload during refactors causes compile failures or, in some specialized visitor cases, semantic gaps.

## Test/Build Signals
Compilation is the main signal for this file because the visitor interfaces are statically checked across the codebase.
The existence of both `DefaultHIRVisitor` and `HIRFullVisitorBase` indicates two intended extension styles: recursive analysis by override of a few hooks, or targeted non-recursive interception with no-op defaults.
