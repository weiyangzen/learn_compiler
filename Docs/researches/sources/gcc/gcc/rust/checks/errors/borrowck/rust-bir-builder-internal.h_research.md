# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-bir-builder-internal.h

## Purpose
- Provides the shared lowering infrastructure used by all BIR builders.
- Centralizes mutable build state, statement emission helpers, CFG construction, HIR-to-type resolution, region binding, and expression-result conventions.

## Important APIs/Data Structures
- `BuilderContext` owns the evolving BIR output: `basic_blocks`, `current_bb`, `place_db`, `region_binder`, `arguments`, `loop_and_label_stack`, and `fn_free_regions`.
- `BuilderContext::LoopAndLabelCtx` captures loop or labeled-block control targets and scope boundaries.
- `AbstractBuilder` offers helper methods for variable declaration, scope management, unwinding, region binding, statement emission, borrowing, moving, and CFG block creation.
- `AbstractExprBuilder` layers expression result handling on top of `AbstractBuilder`, notably `visit_expr`, `return_expr`, `return_place`, `return_unit`, `return_borrowed`, and `take_or_create_return_place`.
- `optional_from_ptr` is a small utility to bridge nullable pointers into `tl::optional`.

## Control Flow
- Builder subclasses use these helpers to mutate the active `BuilderContext` rather than maintaining their own state machines.
- Statement helpers append concrete BIR statements into the current basic block and often update `translated`.
- CFG helpers create blocks, connect jumps, and reposition `current_bb`.
- Type helpers ask the global type-check and name-resolution contexts for HIR types and bindings during lowering.
- Coercion helpers implement the small subset of implicit conversions that matter for borrow checking, mainly autoderef and reference handling.

## Dependencies
- Includes BIR core headers (`rust-bir.h`, `rust-bir-place.h`, `rust-bir-free-region.h`) and HIR/type-check/name-resolution headers.
- Uses `Resolver::TypeCheckContext`, `Resolver2_0::NameResolutionContext`, `TyTy` types, `tl::optional`, and compiler diagnostics/assertion macros.

## Integration Points
- Included by `rust-bir-builder.h`, `rust-bir-builder-expr-stmt.h`, `rust-bir-builder-pattern.h`, `rust-bir-builder-struct.h`, and `rust-bir-builder-lazyboolexpr.h`.
- Defines the operational contract between HIR lowering and the BIR/fact-collection pipeline.
- `PlaceDB` and region allocation decisions made here determine the shape of later borrow facts and dumps.

## Risks
- This header encodes many semantic shortcuts, such as only modeling autoderef coercions and treating constants specially with fake reads.
- `unwind_until` currently has a TODO around stable topological ordering of borrowed locals, so destructor/drop ordering may still be approximate.
- Because many helpers mutate shared global build state, subtle misuse in any caller can corrupt CFG or region state across an entire function.
- Some helper behavior depends on invariants not enforced by the type system, for example that `resolve_variable_or_fn` only sees function types or declared locals.

## Test/Build Signals
- Extensive `rust_assert`, `rust_unreachable`, and `rust_sorry_at` use makes debug builds valuable for catching violated assumptions.
- This header is highly coupled to BIR core types; compile failures here are a strong signal of IR API drift.
- Presence of TODOs and explicit coercion comments documents intentional incompleteness, which is useful when evaluating borrow-check regressions.
