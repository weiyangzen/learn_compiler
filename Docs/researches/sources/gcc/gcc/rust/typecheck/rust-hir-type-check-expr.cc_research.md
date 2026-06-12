# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-expr.cc

## Purpose
This is the main expression type checker for the GCC Rust front end. It resolves HIR expressions to `TyTy::BaseType*`, performs unification/coercion, records inferred types in context, and wires name resolution to the selected callee or operator implementation.

## Important APIs/data structures
- `TypeCheckExpr::Resolve(...)` is the central entry point; it visits an expression, stores the inferred type in `TypeCheckContext`, and unwraps synthetic constant functions to their return type.
- Visitor methods cover a wide range of HIR nodes: tuples, calls, assignments, literals, arithmetic/comparison operators, blocks, ranges, arrays, field/method access, loops, borrows/dereferences, casts, matches, closures, inline asm, and more.
- `ResolveOpOverload(...)` and `resolve_operator_overload(...)` implement overloaded operator dispatch through lang-item traits and `MethodResolver`.
- `resolve_fn_trait_call(...)` recognizes `Fn`/`FnMut`/`FnOnce` receiver bounds and lowers a call expression into a method-style check.
- `validate_arithmetic_type(...)` encodes built-in operator legality for primitive/inference categories.

## Control flow
- Most visitor methods recursively resolve subexpressions, then use `unify_site(...)`, `coercion_site(...)`, or `cast_site(...)` to force Rust typing rules.
- Call expressions first resolve the callee, then distinguish ADT constructor calls, function-trait calls, and ordinary `FnType`/`FnPtr` invocation.
- Method calls probe candidates with `MethodResolver`, resolve ambiguity with default-method handling, compute the adjusted receiver via `Adjuster`, store autoderef mappings for codegen, apply any impl/generic substitutions, and finally delegate argument checking to `TyTy::TypeCheckMethodCallExpr::go(...)`.
- Arithmetic, comparison, negation, indexing, dereference, and compound-assignment expressions first try operator overloading through lang items; if that fails, they fall back to built-in legality checks and direct unification.
- Block, loop, while, break, continue, return, if, and match expressions use context-managed return/loop state plus least-upper-bound style coercions to compute control-flow-sensitive result types.
- Closures synthesize tupled argument types, infer or resolve return types, compute captures from the name-resolution context, build a `TyTy::ClosureType`, and currently auto-inherit an `FnOnce` bound.

## Dependencies
- Heavily depends on `TypeCheckBase`, `TypeCheckStmt`, `TypeCheckPattern`, `TypeCheckItem`, `TypeCheckStructExpr`, `TypeCheckType`, `MethodResolver`, `PathProbe`, `TraitResolver`, substitution mappers, `TypeCoercionRules`, compile-time constant folding, and both mutable and immutable name-resolution contexts.

## Integration points
- This file is the hub where nearly every helper in the subset converges.
- It records inferred types, operator overload selections, autoderef mappings, and name-usage mappings consumed by later compilation/codegen phases.
- It is also the primary client of trait resolution, path probing, coercion, casts, and method resolution.

## Risks
- The file is large and highly stateful; regressions in context push/pop behavior around returns, loops, closures, and trait defaults can cascade widely.
- Several comments explicitly note simplified or incomplete behavior versus rustc, especially around closures, object traits, range handling, and overloaded operator ambiguity.
- Because operator overloading, method dispatch, and fn-trait calls all store metadata for later phases, mismatches between inferred type and recorded mapping are a likely source of downstream ICEs.
- There are many synthesized implicit HIR/type nodes, so `HirId`/`DefId` bookkeeping errors can surface far from the origin.

## Test/build signals
- This file is the dominant signal source for front-end behavioral tests: expression typing, coercions, overloaded operators, method calls, closures, matches, loops, indexing, casts, and control-flow diagnostics all route here.
- Diagnostic codes visible in this file include `E0572`, `E0423`, `E0618`, `E0609`, `E0599`, `E0592`, `E0268`, and `E0277`, making it a key target for compiler UI tests.
