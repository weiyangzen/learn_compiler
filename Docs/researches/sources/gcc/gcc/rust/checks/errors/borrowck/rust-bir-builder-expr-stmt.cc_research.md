# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-bir-builder-expr-stmt.cc

## Purpose
- Implements expression and statement lowering from Rust HIR into BIR, the borrow-check-oriented intermediate representation used before fact collection.
- Handles most executable constructs in a function body, including temporaries, borrows, calls, control flow, scopes, and pattern-driven statement behavior.

## Important APIs/Data Structures
- `ExprStmtBuilder` methods lower individual HIR node kinds into `PlaceId`s, `Statement`s, `BasicBlock`s, and BIR expression nodes such as `InitializerExpr`, `Operator`, `BorrowExpr`, and `CallExpr`.
- Loop support centers on `BuilderContext::LoopAndLabelCtx`, tracking break/continue blocks, label IDs, and value-carrying break targets.
- Helper builders `LazyBooleanExprBuilder`, `PatternBindingBuilder`, and `StructBuilder` are delegated to for specialized lowering cases.

## Control Flow
- Each `visit(...)` method translates one HIR construct and writes directly into the current `BuilderContext`.
- Expression lowering generally follows the pattern: recursively lower operands, perform moves or coercions, emit assignments or control-flow statements, and set `translated`.
- Control-flow nodes create new basic blocks with `push_switch`, `push_goto`, `start_new_consecutive_bb`, and explicit successor patching to approximate rustc MIR order.
- Blocks push scopes, lower statements until termination, then handle final expressions, labels, and cleanup unwinding.
- Unsupported constructs such as `error propagation`, `unsafe`, `while let`, `match`, `await`, and `async` call `rust_sorry_at`, making the limitation explicit at lowering time.

## Dependencies
- Includes `rust-bir-builder-expr-stmt.h`, `rust-bir-builder-lazyboolexpr.h`, `rust-bir-builder-pattern.h`, `rust-bir-builder-struct.h`, and `rust-hir-expr.h`.
- Relies heavily on helper methods inherited from `AbstractExprBuilder` and `AbstractBuilder` in `rust-bir-builder-internal.h`.

## Integration Points
- Called by the top-level `Builder` in `rust-bir-builder.h` to lower function bodies.
- Produces the BIR CFG and temporary/variable placements later dumped by `rust-bir-dump.cc` and consumed by downstream fact collection.
- Coordinates with pattern and struct builders to keep destructuring and aggregate initialization aligned with the same `BuilderContext`.

## Risks
- This is the central semantic lowering file, so unsupported node kinds directly limit borrow-check coverage.
- CFG stitching is manual; missing successor patches or incorrect scope unwinding would produce subtly wrong liveness and borrow facts.
- Several cases deliberately ignore semantic detail, such as array indices not being tracked in BIR and empty struct expressions collapsing to constants.
- `MethodCallExpr`, inline asm, LLVM asm, and `OffsetOf` are currently empty stubs rather than explicit errors, which risks silent incompleteness if reached.

## Test/Build Signals
- Frequent `rust_assert` and `rust_unreachable` usage provides strong debug-build checks for type assumptions and control-flow invariants.
- Diagnostic `rust_sorry_at` calls are useful negative signals showing which language features are intentionally not yet borrow-checked.
- The file's dependence on many BIR expression kinds makes compile success a good signal that the internal IR API has not drifted.
