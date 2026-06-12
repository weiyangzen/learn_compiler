# Research: sources/cmake/Source/cmGeneratorExpressionEvaluator.cxx

## Purpose
This file implements evaluation of parsed generator-expression syntax trees. It resolves the operator identifier, validates parameter cardinality and literal-only constraints, profiles evaluation/execution phases when available, and dispatches to the concrete `cmGeneratorExpressionNode`.

## Important APIs/Data Structures
- `GeneratorExpressionContent::Evaluate(...)` is the main evaluator for one parsed `$<...>` expression.
- `GeneratorExpressionContent::EvaluateParameters(...)` evaluates parameter subtrees, enforces node-specific parameter counts, and supports short-circuiting via `ShouldEvaluateNextParameter(...)`.
- `GeneratorExpressionContent::ProcessArbitraryContent(...)` handles nodes whose final parameter consumes arbitrary content, preserving comma separators and optionally forcing literal-only input.
- `GetOriginalExpression()` reconstructs the original substring for diagnostics and profiling labels.
- `IdentifierChildren` and `ParamChildren` hold parsed evaluator subtrees for the operator identifier and comma-separated parameters.

## Control Flow
`Evaluate(...)` first profiles the evaluation stage when non-bootstrap builds enable profiling. It concatenates all identifier children, evaluating nested text/genex fragments until it obtains the operator name. That string is passed to `cmGeneratorExpressionNode::GetNode(...)`.

If no node exists, evaluation fails through `reportError(...)`. If the node does not generate content, the evaluator still validates parameter counts so syntax-only expressions can report misuse. Otherwise it calls `EvaluateParameters(...)` to populate a vector of strings and then dispatches to `node->Evaluate(...)`, wrapping that execution in a second profiling scope.

`EvaluateParameters(...)` iterates over each parsed parameter group. For normal parameters it evaluates each child subtree into one concatenated string. For nodes with `AcceptsArbitraryContentParameter()`, the final expected parameter is delegated to `ProcessArbitraryContent(...)`, which preserves embedded commas by iterating over the remaining parameter groups and reinserting separators manually.

After evaluation it enforces the node’s declared cardinality, including fixed arity and symbolic values such as `OneOrMoreParameters`, `TwoOrMoreParameters`, and `OneOrZeroParameters`. Errors are reported against the original expression text.

## Dependencies
- `cmGeneratorExpressionNode.h` for node lookup and evaluation dispatch.
- `cmGenExContext.h` and `cmGenExEvaluation.h` for evaluation state.
- `cmStringAlgorithms.h` for message construction helpers.
- `cmLocalGenerator.h` and `cmake.h` for optional profiling entry creation.
- JSON support in non-bootstrap builds to attach argument metadata to profiling events.

## Integration Points
- Consumes parse trees built from `cmGeneratorExpressionEvaluator` subclasses declared in the header.
- Dispatches into the global node registry in `cmGeneratorExpressionNode.cxx`.
- Uses the shared `reportError(...)` helper from the node layer for consistent diagnostics.
- Passes through the active `cmGeneratorExpressionDAGChecker*` so nested target-property or genex evaluations can remain cycle-aware.

## Risks
- Identifier text is itself evaluated recursively, so malformed or context-sensitive nested expressions can affect operator lookup before parameter validation even begins.
- Nodes that require literal input rely on `ProcessArbitraryContent(...)` checking child evaluator types; parser changes that alter text/genex grouping could affect those validations.
- Short-circuiting is node-driven via `ShouldEvaluateNextParameter(...)`; incorrect node implementations can silently skip parameter evaluation or evaluate too much.

## Test/Build Signals
- Useful tests include unknown identifiers, wrong arity for fixed and symbolic parameter counts, arbitrary-content parameters containing commas, and literal-only nodes receiving nested genex children.
- Non-bootstrap builds have extra profiling behavior; bootstrap builds intentionally compile without the JSON/profiling path.
