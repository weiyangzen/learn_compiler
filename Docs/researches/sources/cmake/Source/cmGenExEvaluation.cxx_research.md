# Research: sources/cmake/Source/cmGenExEvaluation.cxx

## Purpose
Implements the constructor for the mutable per-evaluation state object used while executing compiled generator expressions.

## Important APIs/Data Structures
- `cm::GenEx::Evaluation` aggregates:
  - immutable input context and backtrace,
  - current/head targets,
  - flags such as `Quiet` and `EvaluateForBuildsystem`,
  - mutable collections for dependency targets, seen properties, source-sensitive targets, and max language-standard results.

## Control Flow
- The constructor simply moves the provided `Context` and `Backtrace` into place and stores flags/targets.
- Subsequent generator-expression evaluators mutate the sets/maps/flags held by this object during a single evaluation pass.

## Dependencies
- Depends on `cmGenExContext.h` and the declaration in `cmGenExEvaluation.h`.

## Integration Points
- Created in `cmCompiledGeneratorExpression::Evaluate` and passed to each `cmGeneratorExpressionEvaluator`.
- Acts as the rendezvous point for collecting side-channel evaluation results in addition to the final output string.

## Risks
- The struct is mutable shared state for an evaluation pass; new evaluators must update it carefully to avoid losing dependency or condition-sensitivity information.

## Test/Build Signals
- Most testing is indirect through generator-expression evaluation behavior.
- Build risk is minimal because this TU only implements construction.
