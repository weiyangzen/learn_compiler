# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-visitor.cc

## Purpose
This implementation file defines the default recursive traversal behavior for HIR nodes by implementing `DefaultHIRVisitor::walk(...)` and related helper methods.

## Important APIs/Data Structures
Key helpers include `visit_generic_args`, `visit_qualified_path_type`, `visit_path_expr_segment`, `visit_closure_param`, `visit_loop_label`, `visit_match_arm`, `visit_match_case`, `visit_struct_field`, `visit_function_param`, `visit_named_function_param`, `visit_self_param`, and `visit_where_clause`.
The `walk(...)` overload set covers paths, expressions, items, patterns, statements, trait bounds, and types.
Traversal relies heavily on node APIs from the listed subset such as `get_segments`, `get_generic_args`, `get_type_param_bounds`, `get_pattern`, `get_type`, `get_init_expr`, and the various pattern item vectors.

## Control Flow
This file is the traversal engine for default full-tree visiting. Each `walk` overload recursively visits owned children in source-order or semantic-order, typically after visiting outer or inner attributes where relevant.
Path walking traverses generic arguments and qualified-path components.
Pattern walking descends through subpatterns, range bounds, field patterns, rest-pattern splits, and alternation branches.
Statement walking visits `let` patterns, optional type annotations, optional initializers, and expression statements.
Type walking descends through bounds, base types, lifetimes, function parameters, return types, and array size expressions.

## Dependencies
The file includes `rust-expr.h`, `rust-hir-full-decls.h`, `rust-hir-visitor.h`, `rust-hir-full.h`, and `rust-system.h`. It therefore depends on the complete HIR declaration graph being stable and consistent.

## Integration Points
This file is the concrete realization of the visitor contracts declared in `rust-hir-visitor.h`.
Every node in the listed subset that implements `accept_vis(HIRFullVisitor&)` depends on the corresponding `walk` overload here for default recursive behavior.
The helpers for generic args, path segments, where clauses, and function parameters provide shared traversal logic reused across many node categories.

## Risks
Traversal coverage is only as complete as this overload set. Any newly added node field or node class that is not reflected here will silently disappear from default analyses.
There is a TODO on `visit_path_expr_segment`, signaling the path traversal abstraction is not fully polished even though generic args are currently handled.
Traversal order is semantically important for some consumers, so reordering visits could change diagnostics or analysis behavior even without structural bugs.

## Test/Build Signals
There are no explicit tests in this file. Build-time validation comes from matching the large `walk` overload set to the declarations in `rust-hir-visitor.h`.
Any analysis or transformation built on `DefaultHIRVisitor` effectively serves as an integration test for this traversal logic.
