# Research: sources/cmake/Source/cmRulePlaceholderExpander.cxx

## Purpose
Implements placeholder expansion for generator rule templates, turning symbolic variables such as compiler, linker, source, target, and sysroot placeholders into shell-ready command fragments.

## Important APIs/data structures
The main APIs are the constructor, `ExpandRuleVariables`, and the overridden `ExpandVariable`. Expansion is driven by the `RuleVariables` struct from the header, the `Compilers` and `VariableMappings` maps, `BuildStep`, sysroot strings, and an `OutputConverter`.

## Control flow
Construction selects a path-conversion strategy based on `UseShortPaths`. `ExpandRuleVariables` stores the current `OutputConverter` and replacement record, then invokes the inherited placeholder walker. `ExpandVariable` performs a long ordered dispatch: explicit rule fields first, target-related variants next, compiler/linker assembly with launcher and sysroot injection, generic variable-map lookup after that, and finally a raw-variable fallback.

## Dependencies
Depends on `cmOutputConverter` for shell escaping and path formatting, `cmPlaceholderExpander` for the placeholder traversal engine, `cmStringAlgorithms` for concatenation, and `cmSystemTools` to locate the `CMAKE_COMMAND` executable path.

## Integration points
This code sits on the generator path that emits compile/link/custom-rule command lines. Its output is consumed by buildsystem generators that need correctly quoted, platform-aware command templates.

## Risks
The implementation is stringly typed and relies on exact placeholder spellings, so small naming changes can silently alter generated command lines. `OutputConverter` and `ReplaceValues` are stored as raw pointers during expansion, so lifetime assumptions are strict. Unknown placeholders are returned unchanged, which preserves flexibility but can also hide configuration mistakes.

## Test/build signals
No local tests are referenced, but the breadth of placeholder cases implies generator-level regression tests are the real signal for correctness across compile, link, Swift, Rust, CUDA, and file-set scenarios.
