# Research: sources/gcc/gcc/rust/typecheck/rust-tyty-call.cc

## Purpose
Implements type checking for function-style calls and method calls after the callee has been resolved into a `TyTy` callable form. It is responsible for arity checks, argument type coercion, limited C-variadic validation, receiver unification, and choosing the resulting return type.

## Important APIs/Data Structures
- `emit_unexpected_argument_error(...)`: emits Rust `E0061` with singular/plural wording.
- `TypeCheckCallExpr::visit(ADTType&)`: validates tuple-struct and tuple-variant constructor calls.
- `TypeCheckCallExpr::visit(FnType&)`: checks normal function items, including variadic-ABI restrictions.
- `TypeCheckCallExpr::visit(FnPtr&)`: checks function pointer calls.
- `TypeCheckMethodCallExpr::go(...)` and `check(FnType&)`: method-call path using preadjusted `self`.
- Uses `TyWithLocation`, `Resolver::TypeCheckExpr::Resolve`, `Resolver::coercion_site`, and `Resolver::unify_site`.

## Control Flow
- Constructor calls:
  - Reject non-tuple ADT variants with `E0618`.
  - Check argument count against `VariantDef::num_fields()`.
  - Type-check each argument expression and coerce it to the corresponding field type.
  - Clone the ADT as the resolved call result.
- Function item calls:
  - Enforce exact arity unless the function is variadic.
  - Type-check each argument and coerce it against the declared parameter type for fixed parameters.
  - For extra variadic arguments, reject ABI-invalid narrow integers, `f32`, `bool`, and raw function-definition values with `E0617` plus fix-its.
  - Monomorphize the callee and return a monomorphized clone of its return type.
- Function pointer calls:
  - Similar to function items but without variadic handling or monomorphization state on the callee object.
- Method calls:
  - First unify `self` against `type.get_self_type()`.
  - Count the receiver as an implicit first parameter.
  - Coerce remaining arguments against parameters 1..N.
  - Monomorphize the function and clone the return type.

## Dependencies
- Includes `rust-tyty-call.h`, `rust-hir-type-check-expr.h`, and `rust-type-util.h`.
- Relies heavily on diagnostics support, HIR expression nodes, `FnType`/`FnPtr`/`ADTType`, and the global `Analysis::Mappings`.

## Integration Points
- Invoked by the expression type checker once name/path/method resolution has already chosen a callee candidate.
- Cooperates with coercion and unification infrastructure rather than performing structural compatibility checks directly.
- For methods, it assumes autoderef/autoref and receiver adjustment were already computed elsewhere and supplied as `adjusted_self`.

## Risks
- Unsupported callable kinds still route to `rust_unreachable()`, so new callable `TyTy` nodes require explicit extension here.
- `FnType::monomorphize()` mutates bound/projection state before cloning the return type; shared `FnType` objects must be used carefully.
- Variadic validation is intentionally partial and C-ABI-specific; unsupported argument forms fall through without richer checks.

## Test/Build Signals
- No local tests.
- Expected signals are compiler diagnostics `E0061`, `E0617`, `E0618`, and successful typing of ordinary, variadic, tuple-constructor, and method calls.
