# Research: sources/cmake/Source/cmGeneratorExpression.h

## Purpose
Declares the public and semi-public API for CMake's generator-expression system, including raw expression parsing, compiled-expression evaluation, preprocessing helpers, and an interpreter utility bound to a target/configuration context.

## Important APIs/Data Structures
- `cmGeneratorExpression` exposes `Parse`, static `Evaluate`, `Preprocess`, `Collect`, `Split`, `Find`, `IsValidTargetName`, `StripEmptyListElements`, `ReplaceInstallPrefix`, and `ForbidGeneratorExpressions`.
- `PreprocessContext` distinguishes full stripping from build-interface and install-interface selection.
- `cmCompiledGeneratorExpression` stores evaluator nodes, input text, output cache, dependency/target/property discovery state, and sensitivity flags.
- `cmGeneratorExpressionInterpreter` holds a reusable local-generator/config/head-target context for repeated property evaluation.

## Control Flow
- The API separates compile and execute phases: parse once into `cmCompiledGeneratorExpression`, then evaluate many times under different contexts when needed.
- Compiled expressions expose both the resulting string and side-channel metadata such as dependent targets and seen target properties.
- The interpreter utility packages the common "compile then evaluate against one property" flow and wires in a DAG checker internally.

## Dependencies
- References `cmLocalGenerator`, `cmGeneratorTarget`, `cmListFileBacktrace`, and forward declarations for parser/evaluator support types.
- Uses STL maps, sets, vectors, strings, and `cm::string_view`.

## Integration Points
- This header is the primary contract consumed by generator backends, target-property readers, and install/export preprocessing code.
- `cmCompiledGeneratorExpression` methods expose enough metadata for callers to decide whether reevaluation is needed when context changes.

## Risks
- The API surface is broad and mixes user-facing helpers with internal metadata access, so accidental semantic changes can ripple widely.
- Mutable cached members inside `cmCompiledGeneratorExpression` mean thread-safety is not implied; callers must treat instances as evaluation-context-sensitive objects.

## Test/Build Signals
- Interface tests should cover parse/evaluate lifecycle, metadata getters, sensitivity flags, and interpreter reuse expectations.
- Build sensitivity is moderate because many generator and target subsystems depend on these declarations.
