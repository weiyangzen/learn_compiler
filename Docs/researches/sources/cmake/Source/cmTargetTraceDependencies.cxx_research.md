# Research: sources/cmake/Source/cmTargetTraceDependencies.cxx

## Purpose
Implements source-level dependency tracing for a generator target, discovering generated sources, custom-command dependencies, and utility/codegen relationships needed before buildsystem emission.

## Important APIs/Data Structures
`cmTargetTraceDependencies` stores the active `cmGeneratorTarget`, owning `cmMakefile`, `cmLocalGenerator`, `cmGlobalGenerator`, a queue of `cmSourceFile*`, a `NameMap` cache from file names to `cmSourcesWithOutput`, and `NewSources` discovered during tracing.

## Control Flow
Construction seeds the queue with target source files across all generator configurations, rejecting dependency loops where an evaluated output depends back on the target's own sources. It also pre-scans pre-build, pre-link, and post-build commands. `Trace()` then repeatedly pops one source, records into `SourceDepends`, follows `OBJECT_DEPENDS`, follows the file's own resolved full path to find generating sources, follows source-added dependencies, and inspects attached custom commands. `FollowName` memoizes lookup of targets/sources that can generate a given path, adds utility/codegen dependencies for generating targets, and queues non-byproduct sources. `CheckCustomCommand` expands generators for every configuration, collects utility references and `DEPENDS`, then classifies each dependency as target-like or file-like.

## Dependencies
Depends on `cmGeneratorTarget`, `cmLocalGenerator`, `cmGlobalGenerator`, `cmCustomCommandGenerator`, `cmSourceFile`, `cmTarget`, `cmSystemTools`, and list/string helpers.

## Integration Points
Updates `cmGeneratorTarget->SourceDepends`, appends newly discovered sources back into `cmTarget` via `AddTracedSources`, and adds target-level utility/codegen dependencies that influence higher-level dependency graphs.

## Risks
This file mixes configure-time and generator-time concepts and must reason across all configurations. Incorrect byproduct handling, utility detection, or path canonicalization can create missing dependencies or false dependency loops. The compatibility heuristic in `IsUtility` is intentionally permissive and could misclassify ambiguous filenames.

## Test/Build Signals
Key signals are fatal loop diagnostics, correct tracing of custom command `DEPENDS`, and inclusion of newly discovered generated sources. Multi-config and byproduct scenarios are important test cases.
