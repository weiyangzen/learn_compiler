# Research: sources/gcc/gcc/rust/checks/errors/rust-const-checker.cc

## Purpose
Implements the HIR-side constant-context validator for Rust-GCC. The file walks crate items and expressions, tracks when traversal is inside a const context, rejects calls to non-const functions from those contexts, rejects mutable references in const functions, and enforces where defaulted const generic parameters are allowed.

## Important APIs/data structures
- `HIR::ConstChecker::go(HIR::Crate&)` drives a whole-crate visitor pass over top-level items.
- `StackedContexts<HirId> const_context` is the central state stack used to know whether the current visit is inside a const function, constant item, static item, enum discriminant, array length expression, `AnonConst`, or `ConstBlock`.
- `check_function_call(HirId fn_id, location_t locus)` resolves a callee item/external item and emits `E0015` if the target is not const-capable.
- `is_const_extern_fn(HIR::ExternalFunctionItem&)` treats `rustc_const_*` attributes as the current marker for const extern functions/intrinsics.
- `ConstGenericCtx`, `ctx_to_str`, `ctx_allows_default`, and `check_default_const_generics(...)` encode per-item rules for default const generic expressions.
- `Analysis::Mappings` is used to map HIR ids to `Function`, `ExternalFunctionItem`, and other item nodes after name resolution has already happened.
- `Resolver2_0::ImmutableNameResolutionContext::get().resolver()` is used from call-expression nodes to map AST node ids back to definitions.

## Control flow
`go` iterates crate items and dispatches the visitor. Most expression visitors are pure recursion and only forward into children. The pass becomes semantic in a small number of places:
- On entry to const-bearing constructs such as `Function` with `is_const()`, `ConstantItem`, `StaticItem`, `EnumItemDiscriminant`, `AnonConst`, `ConstBlock`, and `ArrayType`, it pushes the current HIR id onto `const_context`, visits the body/expression, then pops.
- `visit(CallExpr)` resolves the callee path, maps the definition to a HIR id, then calls `check_function_call` before traversing arguments.
- `check_function_call` returns immediately outside const contexts. Inside one, it separately checks normal HIR `Function` items and `ExternalFunctionItem`s, allowing only const functions or extern items tagged through `is_const_extern_fn`.
- Item visitors for `Function`, `TypeAlias`, `StructStruct`, `TupleStruct`, `Enum`, `Union`, `Trait`, and `ImplBlock` call `check_default_const_generics` with a context-specific enum value.
- `visit(ReferenceType)` is a second semantic gate: inside a const context, `&mut` produces `E0658`.
- `visit(MatchExpr)` notably only visits the scrutinee and arm expressions, not arm patterns or guards, so const validation of those substructures is currently absent from this pass.

## Dependencies
- HIR node classes from `rust-hir*.h` and `rust-hir-item.h`.
- Name-resolution state through immutable resolution context.
- `Analysis::Mappings` for node-id to HIR-id/item lookups.
- GCC/Rust diagnostic helpers such as `rust_error_at`, `rust_unreachable`, and `ErrorCode`.
- Attribute/path string inspection for extern const-ness.

## Integration points
- Runs after name resolution and HIR mapping, because `CallExpr` checks depend on resolved node ids and mapped HIR items.
- Consumes item qualifiers (`is_const`) and generic parameter lists produced by earlier parsing/lowering phases.
- Shares the same HIR visitor pattern as `UnsafeChecker` and `PatternChecker`, so it fits into the front end’s semantic-check pipeline rather than code generation.
- Its `is_const_extern_fn` contract implicitly depends on upstream attribute handling for `rustc_const_*`.

## Risks
- `visit(MethodCallExpr)` only traverses receiver/arguments and never resolves the method target, so constness of methods is not enforced here.
- `MatchExpr` traversal skips guards and patterns, which may miss const-invalid operations there.
- Async, await, inline asm, LLVM inline asm, and `offset_of` visitors are stubs or no-ops; any intended const restrictions for them must be enforced elsewhere.
- The extern-function rule is attribute-name based and marked FIXME/TODO, so it may diverge from rustc behavior or future intrinsic metadata.
- `StaticItem` bodies are treated as const contexts through the same stack as `const` items; if Rust semantics distinguish mutable/statics more finely, this file does not.

## Test/build signals
- Diagnostic strings and explicit error codes are strong test anchors: `E0015` for non-const calls and `E0658` for mutable references in const functions.
- Build-time dependencies on `Resolver2_0`, `Analysis::Mappings`, and HIR visitor interfaces indicate this file belongs to semantic analysis, not later GCC tree lowering.
- Repeated TODO/FIXME comments point to missing coverage areas that should have targeted regression tests, especially const methods, guards, async/await, and extern-const handling.
