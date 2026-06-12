# Research: sources/gcc/gcc/rust/util/rust-inline-visitor.h

## Purpose
This header implements a composable inline-visitor builder that assembles a concrete visitor class from chained lambdas, reducing boilerplate when only a few `visit` overloads are needed.

## Important APIs/data structures
- `EmptyVisitor<TargetVisitor>` terminates the inheritance chain and consumes the final `nullptr`.
- `VisitorWrapper<BaseVisitor, Args>` stores pending constructor arguments and exposes:
  - nested `Visitor<T, F>` which overrides `visit(T &)` with a stored lambda
  - `on<T>(F &&f)` to add another overload
  - `end_visitor()` to materialize the final concrete visitor when constructible.
- Entry point: `begin_visitor<TargetVisitor>()`.

## Control flow
- Each `on<T>` call wraps the previous visitor type in a new derived type that adds one more `visit(T&)` override and stores the lambda plus the previous argument chain.
- `end_visitor()` is SFINAE-gated so it only exists when the current `BaseVisitor` is constructible from the accumulated argument list, avoiding accidental abstract return types.
- Dispatch at runtime is just normal virtual `visit` dispatch on the generated class.

## Dependencies
- Includes `rust-system.h`.
- Requires the target visitor base class to define `visit` methods and support inheritance.

## Integration points
- Useful anywhere the frontend uses classic visitor interfaces over AST or HIR but wants localized handling code instead of dedicated visitor subclasses.
- The file comment mentions it as an “improved implementation of the inline visitor,” suggesting it replaces a more verbose prior pattern in gccrs.

## Risks
- Template error messages can be difficult if the target visitor base is not shaped as expected.
- Lambdas are moved through a linked-list-like `std::pair` argument chain; debugging the generated type stack is not pleasant.
- The generated visitor only overrides `visit(T&)` signatures explicitly added, so missed node types fall back to inherited behavior.

## Test/build signals
- No selftests are present.
- The comments call out a bug in the reference implementation and explain why this version gates `end_visitor()`, which is a useful correctness signal.
