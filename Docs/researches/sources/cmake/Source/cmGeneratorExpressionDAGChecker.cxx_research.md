# Research: sources/cmake/Source/cmGeneratorExpressionDAGChecker.cxx

## Purpose
This implementation enforces cycle detection and context classification while generator expressions recurse through target properties. It decides whether a nested property lookup is a valid DAG edge, an immediate self-reference, a longer dependency cycle, or a repeated traversal of an already-seen transitive property.

## Important APIs/Data Structures
- `cmGeneratorExpressionDAGChecker::cmGeneratorExpressionDAGChecker(...)` initializes the checker, infers whether the top-level property is transitive, and records seen `(target, property)` pairs for transitive traversals.
- `Result Check() const` returns the precomputed graph status.
- `void ReportError(cm::GenEx::Evaluation*, std::string const&)` converts cycle states into fatal diagnostic messages and walks parent frames to print loop steps.
- `Result CheckGraph() const` performs the actual parent-chain walk for cycle detection.
- Classification helpers such as `EvaluatingTransitiveProperty()`, `EvaluatingGenexExpression()`, `EvaluatingCompileExpression()`, `EvaluatingLinkExpression()`, `EvaluatingLinkLibraries(...)`, and `EvaluatingSources()` let node evaluators branch on the active property family.
- `Seen` is a `std::map<cmGeneratorTarget const*, std::set<std::string>>` stored on the top checker to suppress redundant re-evaluation of transitive properties.

## Control Flow
The constructor captures the parent chain, target, property name, original expression content, backtrace, and whether link-library computation is in progress. It determines whether the top property is transitive by querying `Target->IsTransitiveProperty(...)`, then runs `CheckGraph()`. If the traversal is still a DAG and the evaluation is for a transitive property, it consults the top-level `Seen` map to turn repeated visits into `ALREADY_SEEN`.

`CheckGraph()` is a linear walk up `Parent`, comparing both `Target` and `Property`. Matching the immediate parent yields `SELF_REFERENCE`; matching any older ancestor yields `CYCLIC_REFERENCE`; otherwise the traversal is `DAG`.

`ReportError()` is only active for non-DAG results. It marks `eval->HadError`, honors quiet mode, emits a special self-reference message for the direct-parent case, and otherwise prints a generic loop header followed by one message per ancestor frame using stored backtraces and original expressions.

The classification helpers mostly inspect `Top->Property`, so nested evaluators reason about the outermost property family rather than only the current nested lookup.

## Dependencies
- `cmGenExContext.h` and `cmGenExEvaluation.h` for evaluation state and backtraces.
- `cmGeneratorExpressionEvaluator.h` for `GeneratorExpressionContent`.
- `cmGeneratorTarget.h` for transitive-property queries and target identity.
- `cmLocalGenerator.h`, `cmake.h`, and `cmMessageType.h` for fatal diagnostics.
- `cmStringAlgorithms.h` and `cmext/string_view` for property-prefix and suffix checks.

## Integration Points
- `cmGeneratorExpressionNode` creates this checker before evaluating nested `$<TARGET_PROPERTY:...>`, `$<GENEX_EVAL:...>`, and related expressions.
- `cmGeneratorTarget::IsTransitiveProperty(...)` influences both cycle semantics and whether `Seen` suppression is enabled.
- `cm::GenEx::Evaluation` receives `HadError` updates and the resulting fatal messages.
- Link-related nodes rely on helpers like `EvaluatingLinkLibraries()` and `IsComputingLinkLibraries()` to restrict expressions such as `$<LINK_LIBRARY:...>`.

## Risks
- Cycle identity is keyed only by target pointer plus property string; correctness depends on property names being normalized consistently before the checker is created.
- `ALREADY_SEEN` is only applied for transitive properties, so non-transitive repeated traversals are intentionally allowed and must remain harmless elsewhere.
- Error reporting for cycles emits multiple fatal messages, one per loop step, so callers must tolerate partially constructed diagnostics before global fatal-error state aborts further work.

## Test/Build Signals
- The file includes no direct test hooks, but its diagnostics clearly target generator-expression recursion cases such as self-referential target properties and dependency loops.
- Property-family helper coverage is a useful signal: compile, link, link-options, linker-launcher, source, and nested-genex paths all have specialized predicates, implying tests should exercise each family.
- The implementation has no platform-specific branches; build sensitivity is mostly tied to availability of the surrounding generator-expression and target APIs.
