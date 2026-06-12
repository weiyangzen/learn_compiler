# Research: sources/gcc/gcc/rust/backend/rust-compile-expr.cc

## Purpose
This file is the central HIR expression lowering engine for gccrs. It translates Rust expressions into GCC trees, emits side-effecting statements into the current backend context, applies type-driven coercions and adjustments, handles overloaded operators and method dispatch, and synthesizes closure and match machinery.

## Important APIs/Data Structures
- `CompileExpr::Compile()` dispatches the HIR visitor and returns the lowered `tree`.
- Expression handlers cover tuples, literals, assignments, arithmetic/logical/comparison ops, casts, blocks, structs, fields, loops, breaks/continues, borrows/dereferences, matches, calls, method calls, arrays, ranges, closures, and inline asm.
- Helper subsystems include:
- `resolve_operator_overload()` for lang-item based operator lowering.
- `get_fn_addr_from_dyn()` / `get_receiver_from_dyn()` for virtual dispatch via trait-object vtables.
- Literal compilers for bool/integer/float/char/byte/string/byte string.
- `type_cast_expression()` for backend conversion rules.
- `array_value_expr()` / `array_copied_expr()` for array constructors.
- Closure synthesis helpers `generate_closure_function()`, `generate_closure_fntype()`, and `generate_possible_fn_trait_call()`.
- Adjustment handlers are implemented here for `HIRCompileBase`: deref, indirection, unsizing to slices, and unsizing to dyn objects.

## Control Flow
- Each `visit()` lowers child expressions recursively, usually consulting `ctx->get_tyctx()` first for TyTy information.
- Statement-like expressions such as `return`, assignment, loops, inline asm, and conditional blocks emit statements into the current context and often return a unit expression.
- Value-producing block/if/match expressions allocate temporaries with `Backend::temporary_variable`, fill them inside nested scopes, then return a `var_expression` referencing the temporary.
- Call lowering distinguishes tuple-struct/enum constructors, normal function calls, const-context restrictions, closure `Fn*` trait calls, method dispatch, dyn dispatch, and variadic functions.
- Closure lowering generates a real backend function declaration, binds captures and destructured parameters, lowers the body, stores the function in the context, and returns a constructed closure object containing captured values.

## Dependencies
- Depends on many sibling lowering helpers: type lowering, pattern compilation, path resolution, block lowering, impl-item lowering, struct-field lowering, asm lowering, and constexpr support.
- Uses TyTy extensively for expression result types, operator overloads, autoderef/autoborrow adjustments, closure metadata, array capacities, and ADT layout decisions.
- Uses GCC tree utilities such as `fold_expr`, `convert_to_integer`, `build_real`, `OBJ_TYPE_REF`, `ARRAY_REF`, and many `Backend::*` constructors.

## Integration Points
- This file is the main consumer of `Context`’s scope/function/loop/closure stacks and cached declarations.
- Trait-method resolution and overloaded operators route back through `HIRCompileBase::resolve_method_address`.
- Match lowering depends on pattern-binding/check helpers; asm lowering depends on `CompileAsm`; closure lowering feeds new functions back into the global compile context.

## Risks
- The file is large and contains many asserts, so unsupported semantic states can still crash compilation.
- Multiple features are explicitly incomplete: floating-point `match`, labeled blocks, async/await, `while let`, `RangeToIncl`, error propagation, some closure move semantics, and several cast/overflow edge cases.
- Some paths rely on hard layout assumptions, especially DST/fat-pointer casts and trait-object field ordering.
- Constant-context behavior can diverge from runtime lowering, particularly for repeated array initialization and function-call restrictions.

## Test/Build Signals
- The file emits rich frontend diagnostics for many unsupported or malformed cases, including Rust error codes like `E0658` and `E0423`.
- Numerous `FIXME`/`TODO` markers identify known semantic and debug-location gaps.
- Because this is the core expression codegen unit, regressions typically surface through broad Rust execution tests, constexpr tests, operator overload tests, closure tests, and backend ICEs in later GCC passes.
