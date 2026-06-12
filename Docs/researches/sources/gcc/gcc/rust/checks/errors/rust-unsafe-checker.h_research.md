# Research: sources/gcc/gcc/rust/checks/errors/rust-unsafe-checker.h

## Purpose
Declares the `HIR::UnsafeChecker` full-HIR visitor used to enforce operations that require unsafe contexts.

## Important APIs/data structures
- Public surface: constructor and `go(HIR::Crate&)`.
- Private semantic helpers: `check_use_of_static`, `check_function_call`, `check_function_attr`.
- `StackedContexts<HirId> unsafe_context` models nested unsafe scopes.
- Stored references to `Resolver::TypeCheckContext`, `Resolver2_0::NameResolutionContext`, and `Analysis::Mappings` show the pass depends on both typing and name resolution.
- Full override coverage across almost all HIR nodes mirrors `ConstChecker`, signaling a crate-wide semantic pass.

## Control flow
The declaration shows a recursive visitor that:
- enters/exits unsafe context at specific nodes;
- inspects path and call sites for unsafe semantics;
- otherwise structurally traverses the HIR.

## Dependencies
- HIR visitor interface.
- name-resolution and type-check context headers.
- stacked-context helper.

## Integration points
- Fits into the semantic error-pass pipeline after mapping and typing.
- The helper split suggests independent integration with static-item rules, function-call rules, and attribute rules.

## Risks
- The massive override surface means any new HIR node kind requires maintenance here to avoid silent semantic gaps.
- The interface does not expose specialized method-resolution helpers, so implementation relies on side-table conventions that may change.

## Test/build signals
- The class layout points to tests for unsafe blocks/functions, unsafe callees, and attribute-driven unsafe requirements, plus structural coverage checks for new HIR nodes.
