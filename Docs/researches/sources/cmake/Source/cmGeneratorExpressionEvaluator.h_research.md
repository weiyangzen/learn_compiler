# Research: sources/cmake/Source/cmGeneratorExpressionEvaluator.h

## Purpose
This header defines the evaluator tree abstraction used after lexing/parsing generator expressions. It separates plain text fragments from `$<...>` content nodes and provides the polymorphic interface used during runtime evaluation.

## Important APIs/Data Structures
- `struct cmGeneratorExpressionEvaluator` is the abstract base with:
  - `enum Type { Text, Generator }`
  - `virtual Type GetType() const`
  - `virtual std::string Evaluate(cm::GenEx::Evaluation*, cmGeneratorExpressionDAGChecker*) const`
- `using cmGeneratorExpressionEvaluatorVector = std::vector<std::unique_ptr<cmGeneratorExpressionEvaluator>>` represents ordered child evaluators.
- `TextContent` stores a raw character pointer plus length for unchanged text spans. It supports `Evaluate(...)`, `Extend(...)`, and `GetLength()`.
- `GeneratorExpressionContent` stores:
  - identifier children
  - parameter child vectors
  - original substring pointer and length
  - helpers `EvaluateParameters(...)`, `ProcessArbitraryContent(...)`, and `GetOriginalExpression()`
- `SetIdentifier(...)` and `SetParameters(...)` transfer parser-built child collections into a `GeneratorExpressionContent` node.

## Control Flow
The design expects a parser to build a heterogeneous tree of `TextContent` and `GeneratorExpressionContent`. Runtime evaluation walks those nodes polymorphically. `TextContent` is trivial and returns its referenced substring directly; `GeneratorExpressionContent` performs full node lookup and parameter processing.

## Dependencies
- Forward declarations for `cm::GenEx::Evaluation`, `cmGeneratorExpressionDAGChecker`, and `cmGeneratorExpressionNode`.
- Standard library support for `std::unique_ptr`, `std::vector`, `std::string`, and size types.

## Integration Points
- The lexer/parser layer constructs these objects.
- The evaluator implementation file and node registry operate on this public interface.
- `GeneratorExpressionContent` instances are passed into diagnostics and DAG checking so callers can recover the original expression text.

## Risks
- `TextContent` stores raw pointers into source text rather than owning copied strings, so lifetime of the original parsed input must exceed evaluator usage.
- Because evaluator trees own children through `unique_ptr`, parsers must hand off ownership cleanly and avoid aliasing subtrees.
- `Extend(...)` on `TextContent` assumes adjacent text tokens share the same backing buffer and ordering.

## Test/Build Signals
- The header suggests parser-focused tests should verify text coalescing into `TextContent` and correct assembly of identifier/parameter child vectors.
- The raw-pointer storage model is a build-time signal that parser/evaluator objects are intended for in-memory use tied to the lifetime of the original input string.
