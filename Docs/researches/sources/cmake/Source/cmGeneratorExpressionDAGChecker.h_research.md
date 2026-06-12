# Research: sources/cmake/Source/cmGeneratorExpressionDAGChecker.h

## Purpose
This header declares the state object used to guard generator-expression evaluation against self-reference and cyclic target-property traversal. It also exposes context queries that let evaluators distinguish compile, link, source, and nested-genex evaluation modes.

## Important APIs/Data Structures
- `enum Result { DAG, SELF_REFERENCE, CYCLIC_REFERENCE, ALREADY_SEEN }` defines the possible graph outcomes.
- `enum class ComputingLinkLibraries { No, Yes }` tracks whether the caller is computing actual link dependency graphs rather than merely evaluating arbitrary link-related properties.
- The constructor accepts target, property, original expression content, parent checker, evaluation context, optional backtrace, and optional link-library mode.
- `Check()` returns the cached result.
- `ReportError(...)` emits diagnostics for invalid recursion.
- Mode queries:
  - `EvaluatingTransitiveProperty()`
  - `EvaluatingGenexExpression()`
  - `EvaluatingPICExpression()`
  - `EvaluatingCompileExpression()`
  - `EvaluatingLinkExpression()`
  - `EvaluatingLinkOptionsExpression()`
  - `EvaluatingLinkerLauncher()`
  - `EvaluatingLinkLibraries(...)`
  - `EvaluatingSources()`
  - `IsComputingLinkLibraries()`
- Policy-like flags `TransitivePropertiesOnly` and `CMP0131` are toggled through setters/getters and consulted by expressions such as `$<COMPILE_ONLY:...>` and `$<LINK_ONLY:...>`.
- Internal state includes the parent chain, top checker pointer, current target, property string, `Seen` map for transitive properties, optional content pointer, backtrace, and cached `CheckResult`.

## Control Flow
The type is designed for stack-style nesting: each nested property or nested genex evaluation creates a child checker that points to its parent. The constructor performs validation immediately and stores the outcome, so later calls to `Check()` are cheap. Callers may also set transitive-property-only flags on the top checker before deeper evaluations occur.

## Dependencies
- Forward declarations of `cm::GenEx::Context`, `cm::GenEx::Evaluation`, `GeneratorExpressionContent`, and `cmGeneratorTarget`.
- `cmListFileCache.h` for `cmListFileBacktrace`.
- Standard containers `std::map`, `std::set`, and `std::string`.

## Integration Points
- `cmGeneratorExpressionNode` receives this type in every node `Evaluate(...)` signature and creates nested instances for target-property and nested-genex recursion.
- `cmGeneratorTarget` is the identity anchor for cycle detection and the source of top-target queries.
- Evaluation code uses the helper predicates instead of re-deriving property-class rules ad hoc.

## Risks
- Because most mode queries inspect the top checker, misuse of the parent chain would misclassify the entire nested evaluation.
- The API exposes mutable top-level mode flags through setters, so call ordering matters when callers want compile-only or CMP0131-sensitive behavior.
- `Seen` is internal and opaque; debugging repeated-suppression behavior depends on understanding constructor side effects rather than explicit API calls.

## Test/Build Signals
- The header’s public surface suggests tests should verify all `Result` cases and each mode-query branch.
- Its reliance on forward declarations keeps compile-time coupling low; implementation churn in `cmGeneratorTarget` or evaluation structs is less likely to force rebuilds of all users.
