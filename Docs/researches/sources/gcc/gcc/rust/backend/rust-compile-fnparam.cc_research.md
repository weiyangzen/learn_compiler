# Research: sources/gcc/gcc/rust/backend/rust-compile-fnparam.cc

## Purpose
This file lowers Rust function and method parameters into backend parameter variables, including destructuring support for non-identifier patterns.

## Important APIs/Data Structures
- `CompileFnParam::compile()` dispatches parameter patterns through a `HIRPatternVisitor`.
- `visit(IdentifierPattern)` and `visit(WildcardPattern)` create direct backend parameters, applying immutability when needed.
- `visit(TuplePattern)`, `visit(StructPattern)`, `visit(TupleStructPattern)`, and `visit(ReferencePattern)` create anonymous temporary parameters and then bind subpatterns through `CompilePatternBindings`.
- `CompileSelfParam::compile()` maps Rust receiver mutability/reference kinds onto backend parameter mutability.

## Control Flow
- Construction captures the function declaration, target type, and source location.
- Simple patterns become one backend `parameter_variable`.
- Complex patterns allocate a temporary parameter name via `create_tmp_var_name("RSTPRM")`, mark it immutable, then immediately register pattern bindings against `Backend::var_expression(compiled_param, locus)`.

## Dependencies
- Includes `rust-compile-pattern.h` for destructuring/binding emission.
- Uses backend helpers for parameter creation and immutable-type wrapping.
- Includes `gimple-expr.h`, though the file primarily works at the backend-declaration level.

## Integration Points
- Used directly from function lowering in `rust-compile-base.cc`.
- The inserted bindings become visible to expression lowering when parameter names are referenced inside function bodies.

## Risks
- Temporary-parameter destructuring depends on pattern binding code matching the runtime layout of the parameter type.
- Mutability is baked into the declared parameter type early; mistakes here affect all later accesses.
- Pattern coverage is limited to a subset of HIR pattern kinds that make sense for parameters.

## Test/Build Signals
- The file uses few explicit diagnostics and instead assumes prior semantic analysis has validated pattern forms.
- Regression signals are likely to appear in function-body name lookup or destructured-parameter execution tests rather than during declaration setup alone.
