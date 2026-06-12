# Research: sources/cmake/Source/cmRulePlaceholderExpander.h

## Purpose
Declares the rule-template placeholder expander used by CMake generators to materialize shell command lines.

## Important APIs/data structures
Defines `cmRulePlaceholderExpander`, the `UseShortPaths` option, and the large `RuleVariables` struct that enumerates the supported substitution inputs for compile, link, dependency-scan, Swift, Rust, CUDA, and launcher-related cases.

## Control flow
The header exposes `ExpandRuleVariables` as the public operation and `ExpandVariable` as the private override used by the inherited placeholder-expansion engine. The class structure shows that one expander instance holds reusable maps and build-step context while per-call values are passed separately in `RuleVariables`.

## Dependencies
Inherits from `cmPlaceholderExpander`, uses `cmBuildStep` from `cmGeneratorOptions.h`, and forward-declares `cmOutputConverter`.

## Integration points
Acts as a bridge between generator-specific rule assembly and the generic placeholder walker from the base class. Callers populate `RuleVariables` and then feed the expander the template string to rewrite.

## Risks
`RuleVariables` is a wide struct of nullable C-string fields, so correctness depends on callers setting a consistent subset for each rule kind. The interface is efficient but not type-safe, which makes accidental placeholder omissions easy.

## Test/build signals
The header’s broad placeholder inventory is the main local signal: any new rule token usually requires touching this interface and generator tests that exercise the corresponding build step.
