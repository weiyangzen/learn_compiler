# Research: sources/gcc/gcc/rust/backend/rust-compile-expr.h

## Purpose
This header declares `CompileExpr`, the main HIR expression visitor that lowers Rust expressions into GCC `tree` nodes.

## Important APIs/Data Structures
- `CompileExpr::Compile(HIR::Expr&, Context*)` is the central expression-lowering entrypoint.
- The visitor implements handlers for literals, calls, method calls, blocks, loops, matches, arrays, structs, borrows/dereferences, casts, ranges, closures, inline asm, and operator expressions.
- Helper APIs cover dynamic dispatch (`get_fn_addr_from_dyn`, `get_receiver_from_dyn`), overloaded operators, literal specialization, array construction, closure generation, and closure `Fn`/`FnMut`/`FnOnce` call synthesis.

## Control Flow
- Callers pass a HIR expression plus the shared compile context.
- The static `Compile` method constructs a visitor, dispatches via `accept_vis`, and returns the final `translated` GCC tree.
- Specialized helpers are used for semantic subproblems like dyn dispatch, operator overload resolution, and closure lowering.

## Dependencies
- Inherits from `HIRCompileBase` and `HIR::HIRExpressionVisitor`.
- Depends on HIR expression classes, TyTy types, and GCC tree abstractions through included base headers.

## Integration Points
- This visitor is called from block lowering, statement lowering, asm lowering, function-body lowering, constant lowering, and pattern-based match/codegen helpers.
- It is the main consumer of `Context`’s type lookups, adjustment maps, loop stacks, and closure bindings.

## Risks
- The surface area is very broad; any semantic mismatch here affects most executable Rust codegen.
- Some visitor methods are intentionally stubbed (`await`, `async`, `while let`, error propagation, `RangeToIncl`), so feature coverage is incomplete by design.

## Test/Build Signals
- This file’s correctness is validated indirectly by almost every Rust expression test in the compiler.
- Unimplemented handlers signal areas where frontend acceptance may exceed backend support.
