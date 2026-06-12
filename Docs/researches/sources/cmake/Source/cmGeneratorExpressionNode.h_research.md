# Research: sources/cmake/Source/cmGeneratorExpressionNode.h

## Purpose
This header defines the abstract interface for concrete generator-expression operators and declares the shared lookup and error-reporting entry points used by the evaluator layer.

## Important APIs/Data Structures
- `struct cmGeneratorExpressionNode` provides the polymorphic contract:
  - `virtual bool GeneratesContent() const`
  - `virtual bool RequiresLiteralInput() const`
  - `virtual bool AcceptsArbitraryContentParameter() const`
  - `virtual int NumExpectedParameters() const`
  - `virtual bool ShouldEvaluateNextParameter(std::vector<std::string> const&, std::string&) const`
  - `virtual std::string Evaluate(...) const = 0`
- Special symbolic parameter-count constants:
  - `DynamicParameters`
  - `OneOrMoreParameters`
  - `TwoOrMoreParameters`
  - `ZeroOrMoreParameters`
  - `OneOrZeroParameters`
- Static helpers:
  - `EvaluateDependentExpression(...)` for reparsing nested content
  - `GetNode(...)` for identifier lookup
- Free function `reportError(...)` standardizes diagnostics.

## Control Flow
The evaluator resolves an identifier to a `cmGeneratorExpressionNode`, asks the node for arity and evaluation policy, optionally short-circuits parameter evaluation via `ShouldEvaluateNextParameter(...)`, and then calls `Evaluate(...)`. The header’s default implementations establish a common baseline: nodes generate content, do not require literal input, accept one parameter, and evaluate every parameter unless they override those rules.

## Dependencies
- Forward declarations for `cm::GenEx::Evaluation`, `cmGeneratorTarget`, `GeneratorExpressionContent`, and `cmGeneratorExpressionDAGChecker`.
- Standard library `std::string` and `std::vector`.

## Integration Points
- `cmGeneratorExpressionEvaluator` relies on this interface for all semantic execution.
- Concrete node instances in `cmGeneratorExpressionNode.cxx` derive from this type and populate the global registry.
- `cmGeneratorExpressionDAGChecker` is part of the runtime evaluation signature, making recursion and mode-awareness a first-class concern for nodes.

## Risks
- The interface is permissive by default; a new node that forgets to override arity or literal-input requirements can accidentally accept invalid syntax.
- `ShouldEvaluateNextParameter(...)` can influence short-circuit semantics, so incorrect overrides may suppress side effects such as error discovery in skipped parameters.
- The separation between `GeneratesContent()` and `Evaluate(...)` means callers must respect both contracts; syntax-only nodes still need evaluation-path handling for validation.

## Test/Build Signals
- The symbolic arity constants imply test cases for fixed-arity, optional, and variadic nodes.
- Because the interface is narrow and stable, most regression risk sits in concrete-node implementations rather than in this header, but any signature change would force broad rebuilds across the generator-expression subsystem.
