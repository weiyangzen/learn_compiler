# Research: sources/cmake/Source/cmGeneratorExpression.cxx

## Purpose
Implements parsing, preprocessing, evaluation, validation, and helper utilities for CMake's `$<...>` generator-expression language.

## Important APIs/Data Structures
- `cmGeneratorExpression::Parse` compiles raw input into a `cmCompiledGeneratorExpression`.
- `cmGeneratorExpression::Evaluate` provides a one-shot static evaluation path.
- `cmCompiledGeneratorExpression::Evaluate` runs compiled evaluator nodes under a `cm::GenEx::Evaluation` object.
- Utility APIs include `Split`, `Preprocess`, `Collect`, `ForbidGeneratorExpressions`, `Find`, `IsValidTargetName`, `StripEmptyListElements`, and `ReplaceInstallPrefix`.
- Internal helpers such as `extractAllGeneratorExpressions`, `stripExportInterface`, and `prefixItems` manipulate generator-expression-containing list strings without fully evaluating them.

## Control Flow
- Construction stores a `cmake` instance and optional backtrace for diagnostics/profiling.
- Parsing tokenizes input with `cmGeneratorExpressionLexer`, notes whether any generator expression was seen, and if so parses evaluator nodes with `cmGeneratorExpressionParser`.
- Evaluation creates a `cm::GenEx::Context` and `cm::GenEx::Evaluation`, then executes each compiled evaluator node in order, concatenating output while collecting seen properties, dependency targets, sensitivity flags, and max-language-standard data.
- `Preprocess` handles non-evaluating transforms such as stripping all generator expressions or selecting build/install interface branches from export properties.
- `Collect` and `ForbidGeneratorExpressions` scan for expressions structurally, allowing selected top-level expression names while rejecting nested or forbidden usage with fatal diagnostics.
- `cmGeneratorExpressionInterpreter::Evaluate` caches a compiled expression and evaluates it with a DAG checker configured for a specific target property.

## Dependencies
- Uses lexer/parser/evaluator support classes: `cmGeneratorExpressionLexer`, `cmGeneratorExpressionParser`, `cmGeneratorExpressionEvaluator`, and `cmGeneratorExpressionDAGChecker`.
- Integrates with `cmLocalGenerator`, `cmGeneratorTarget`, `cmMakefile`, `cmSystemTools`, `cmsys::RegularExpression`, and optional profiling in `cmake`.
- Relies on `cmGenExContext` and `cmGenExEvaluation` for runtime state.

## Integration Points
- Central engine for generator expressions appearing in target properties, export files, install interfaces, and other generate-time strings.
- Feeds target/property dependency discovery back to higher-level generation logic through `GetTargets`, `GetSeenTargetProperties`, and language-standard maps.
- Property-validation code uses `ForbidGeneratorExpressions` to reject genex syntax where configure-time literal values are required.

## Risks
- String-oriented preprocessing utilities (`Split`, interface stripping, collection) must preserve list semantics while respecting nested `$<...>` syntax; off-by-one or nesting bugs would be hard to diagnose.
- Evaluation is side-channel heavy: output text, dependency targets, condition-sensitivity flags, and error propagation all share the same pass.
- The code has bootstrap and profiling conditionals plus extensive target/property coupling, so refactors can easily break non-obvious consumers.

## Test/Build Signals
- High-value tests cover nested expressions, preprocessing of build/install interface fragments, forbidden-expression diagnostics, list splitting around genex boundaries, target-name validation, and dependency-target collection.
- Compile-time signals include optional profiling under non-bootstrap builds and dependence on the generated lexer/parser stack.
