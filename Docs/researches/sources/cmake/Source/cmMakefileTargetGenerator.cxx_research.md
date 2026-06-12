# Research: sources/cmake/Source/cmMakefileTargetGenerator.cxx

## Purpose
Implements the shared Unix Makefile target-generation engine used by executable, library, and utility target generators. It creates per-target rule files, object rules, dependency scanning rules, clean rules, link scripts, response files, and custom-command integration.

## Important APIs/data structures
- Factory: `cmMakefileTargetGenerator::New`.
- High-value methods: `CreateRuleFile`, `WriteTargetBuildRules`, `WriteCommonCodeRules`, `WriteObjectRuleFiles`, `WriteTargetDependRules`, `GenerateCustomRuleFile`, `CreateLinkLibs`, `CreateObjectLists`, `CreateResponseFile`.
- Core state includes build/flag/info stream paths, `CleanFiles`, `Objects`, `ExternalObjects`, `ExtraFiles`, `CustomCommandOutputs`, `MultipleOutputPairs`, and progress counters.
- `MacOSXContentGeneratorType` is a nested adapter used by `cmOSXBundleGenerator`.

## Control flow
- Construction binds the generator to `cmLocalUnixMakefileGenerator3`, `cmGlobalUnixMakefileGenerator3`, policy `CMP0113`, and rule-message settings.
- `WriteTargetBuildRules` gathers clean-file inputs, emits custom-command rules, emits macOS content copy rules, tracks external objects, validates source languages, and delegates object compilation to `WriteObjectRuleFiles`.
- `WriteObjectRuleFiles` computes object paths, dependencies, per-source flags/includes/defines, compiler dependency mode, command launchers, code-check wrappers, and optional preprocess/assembly side rules before emitting the make rule.
- `WriteTargetDependRules` writes `DependInfo.cmake` and the `cmake -E cmake_depends` invocation that regenerates dependency files.
- Link-side helpers assemble link rules through response files, link scripts, object lists, and library lists for derived classes.

## Dependencies
- Depends on generator abstractions such as `cmGeneratorTarget`, `cmLocalGenerator`, `cmGlobalUnixMakefileGenerator3`, `cmCustomCommandGenerator`, `cmRulePlaceholderExpander`, and `cmLinkLineComputer`.
- Uses many CMake subsystems: generator expressions, file sets, C++ module status, dependency scanning, compile-command export, PCH, ISPC outputs, manifests, module definition files, and platform-specific response-file behavior.

## Integration points
- Serves as the base implementation for library, executable, and utility target generators.
- Produces `build.make`, `flags.make`, `progress.make`, dependency timestamp files, response files, and `DependInfo.cmake` that later build and scan phases consume.
- Exposes helper behavior that derived classes reuse for library and executable link rule generation.

## Risks
- This file concentrates many behaviors and policies; regressions can affect generation, build execution, dependency scanning, clean behavior, or IDE-export side effects simultaneously.
- Multiple-output handling, response-file decisions, and compiler-generated dependency modes are easy places for subtle platform-specific bugs.
- `CMP0113` handling changes how symbolic dependencies and repeated custom commands are emitted, so policy-sensitive changes need careful compatibility review.

## Test/build signals
- Good signals include regenerated `build.make`/`flags.make`/`DependInfo.cmake`, correct compile and custom-command dependencies, exported compile commands, and successful rebuilds after source or rule changes.
- Coverage should include compiler and CMake dependency scanning, PCH, ISPC, custom commands with depfiles, multiple outputs, response-file thresholds, macOS bundle content, and symbolic outputs.
