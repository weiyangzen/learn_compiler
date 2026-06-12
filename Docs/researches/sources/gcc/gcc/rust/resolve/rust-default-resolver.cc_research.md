# Research: sources/gcc/gcc/rust/resolve/rust-default-resolver.cc

## Purpose
This file implements the default traversal and scope-management logic shared by the resolver passes. It is the execution backbone for the new resolver pipeline: it walks AST nodes, pushes and pops ribs through `NameResolutionContext`, and maintains canonical-path scope state.

## Important APIs/Data Structures
- Implementations of `DefaultResolver::visit(...)` for crate, block, module, function, if-let, trait, impl, enum, struct, union, type alias, closures, constants, statics, and extern crates.
- Hook points used by derived passes: `visit_if_let_patterns(...)`, `maybe_insert_big_self(...)`, `visit_impl_type(...)`, and `visit_extern_crate(...)`.
- `ctx.scoped(...)` and `ctx.canonical_ctx.scope(...)` are the key data-structure operations this file drives.

## Control Flow
Each visitor wraps the underlying AST walk inside lambdas that first establish the right lexical and canonical scope. Simple lexical constructs like blocks and `for` loops use `ctx.scoped(...)`. Named items such as modules, functions, enums, and aliases additionally enter canonical-path scopes. Traits and impls layer scopes: generics first, then trait-or-impl ribs, then item visitation. `visit(AST::ExternCrate&)` resolves the referenced crate through `Analysis::Mappings` and traverses that foreign AST under a synthetic module scope.

## Dependencies
The file depends on AST node definitions and the default AST visitor framework, `Analysis::Mappings`, attribute constants, and the `NameResolutionContext` APIs inherited through the header.

## Integration Points
`TopLevel`, `Early`, and `Late` all inherit from this class, so any traversal or scoping policy here directly shapes both early macro/import resolution and late ordinary name resolution. Canonical-path generation also depends on the exact scoping order implemented here.

## Risks
Several comments mark unresolved design questions, especially around correct rib kinds for some item categories and why certain constant/static scopes exist. The traversal order is semantically important, so seemingly harmless refactors can change shadowing or canonical-path behavior. Lang impl handling also injects type names into the language prelude, which is a non-local side effect.

## Test/Build Signals
This file is assertion-heavy and central to the resolver build path. There are no local unit tests or self-checks, so failures are likely detected only by resolver regression tests or full compiler builds.
