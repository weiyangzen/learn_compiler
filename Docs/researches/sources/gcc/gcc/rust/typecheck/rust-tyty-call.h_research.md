# Research: sources/gcc/gcc/rust/typecheck/rust-tyty-call.h

## Purpose
Declares the call-site type checking helpers that validate regular calls, tuple-struct/tuple-variant constructor calls, and method calls against `TyTy` callable forms. The header is the narrow interface between HIR call expressions and the `TyTy` callable/type visitor machinery.

## Important APIs/Data Structures
- `TypeCheckCallExpr`: a `TyVisitor`-based dispatcher with `go(...)` entry point. It visits a resolved callee `BaseType` and only meaningfully handles `ADTType`, `FnType`, and `FnPtr`.
- `Argument`: lightweight carrier for an already type-checked argument expression, its `Analysis::NodeMapping`, and its source `location_t`.
- `TypeCheckMethodCallExpr`: method-call checker with two `go(...)` overloads, one from `HIR::MethodCallExpr`, one from preassembled argument vectors.
- Stored dependencies are `HIR::CallExpr`/`HIR::MethodCallExpr`, `VariantDef`, `Resolver::TypeCheckContext`, and `Analysis::Mappings`.

## Control Flow
- `TypeCheckCallExpr::go(...)` constructs a checker, dispatches through `BaseType::accept_vis`, and returns the resolved return/result type.
- `TypeCheckMethodCallExpr::go(...)` either type-checks HIR arguments into `Argument` objects or accepts precomputed arguments, then routes into `check(FnType&)`.
- Unsupported visitor cases are marked `rust_unreachable()`, so callers are expected to pre-resolve callees into supported callable kinds.

## Dependencies
- Includes `rust-diagnostics.h` for error paths, `rust-hir-full.h` and `rust-hir-type-check.h` for HIR/type-check integration, `rust-tyty.h` for the type hierarchy, and `rust-tyty-visitor.h` for visitor dispatch.

## Integration Points
- Consumed by the Rust front end expression checker when a path, function item, function pointer, or tuple constructor is called.
- Depends on `VariantDef` metadata from ADTs and on `TypeCheckContext`/`Analysis::Mappings` state for node and location bookkeeping.

## Risks
- Visitor coverage is intentionally partial; any new callable `TyTy` form must update this header and the implementation or it will trip `rust_unreachable()`.
- The method checker assumes the receiver `self` adjustment has already been computed and supplied as `adjusted_self`.

## Test/Build Signals
- There are no local tests or build logic in the header.
- Expected validation comes from compiler diagnostics on arity/type mismatches and successful compilation of function, method, and tuple-constructor calls.
