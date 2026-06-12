# Research: sources/gcc/gcc/rust/backend/rust-compile-fnparam.h

## Purpose
This header declares helpers for lowering Rust function parameters and method `self` parameters into backend `Bvariable` declarations.

## Important APIs/Data Structures
- `CompileFnParam::compile()` has overloads for `HIR::FunctionParam` and generic `HIR::Pattern`.
- The class is a `HIRPatternVisitor`, allowing pattern-shaped parameters to be lowered uniformly.
- `CompileSelfParam::compile()` handles method receiver parameters separately.
- `create_tmp_param_var()` supports destructuring patterns by creating anonymous backend parameters.

## Control Flow
- Callers hand in a function declaration, the resolved backend parameter type, and a locus.
- The visitor dispatches on the parameter pattern, returning either a direct backend parameter or a temporary parameter used as the source for later pattern bindings.

## Dependencies
- Inherits from `HIRCompileBase` and `HIR::HIRPatternVisitor`.
- Depends on backend variable creation APIs and HIR pattern classes.

## Integration Points
- `HIRCompileBase::compile_function()` uses these helpers while setting up function/method parameter lists.
- Complex parameter patterns integrate with `CompilePatternBindings` in the implementation.

## Risks
- Pattern coverage is partial and tailored to supported parameter shapes.
- Destructuring relies on temporary parameters plus separate binding logic, so changes to pattern semantics affect both files.

## Test/Build Signals
- There are no local diagnostics in the declarations; failures appear during implementation-time pattern lowering or later body lookup of inserted bindings.
