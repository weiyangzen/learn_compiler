# Research: sources/cmake/Source/cmGenExEvaluation.h

## Purpose
Declares `cm::GenEx::Evaluation`, the mutable state bundle that accompanies a compiled generator-expression during evaluation.

## Important APIs/Data Structures
- Constructor accepts a `GenEx::Context`, quiet flag, head/current targets, buildsystem-evaluation flag, and backtrace.
- Tracks side effects and discovered facts:
  - `DependTargets` and `AllTargets`,
  - `SeenTargetProperties`,
  - `SourceSensitiveTargets`,
  - `MaxLanguageStandard`,
  - condition-sensitivity booleans and `HadError`.

## Control Flow
- The struct is intended to be constructed once per top-level evaluation and then mutated by nested evaluator nodes as they process tokens and target-property references.
- Separation between `HeadTarget` and `CurrentTarget` supports dependency traversal where the property owner and currently inspected dependent differ.

## Dependencies
- Uses `cmGenExContext`, `cmListFileCache` backtrace types, STL maps/sets/strings, and forward declaration of `cmGeneratorTarget`.

## Integration Points
- Bridges parser/evaluator code with higher-level consumers that need discovered dependency targets or target-property access metadata after evaluation completes.

## Risks
- The accumulation fields can grow large for complex expressions and transitive evaluations.
- Subtle semantics like `HadHeadSensitiveCondition` and `HadLinkLanguageSensitiveCondition` require all evaluator nodes to mark them consistently.

## Test/Build Signals
- Tests should assert propagation of dependency targets, property tracking, and sensitivity flags through representative generator expressions.
- Build sensitivity is low and mostly interface consistency.
