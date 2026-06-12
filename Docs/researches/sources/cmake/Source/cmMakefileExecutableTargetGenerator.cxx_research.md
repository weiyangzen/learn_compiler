# Research: sources/cmake/Source/cmMakefileExecutableTargetGenerator.cxx

## Purpose
`cmMakefileExecutableTargetGenerator.cxx` implements Unix Makefiles emission for executable targets. It writes object-build, device-link, final link, clean, and dependency rules for a `cmGeneratorTarget`, including special handling for Apple bundles, CUDA device linking, response files, symlinks, PDB/import-library artifacts, and relink-before-install flows.

## Important APIs/Data Structures
- `cmMakefileExecutableTargetGenerator(...)`: constructor that selects executable names, sets the custom command driver, and creates an `cmOSXBundleGenerator`.
- `WriteRuleFiles()`: top-level generation pipeline for this target.
- `WriteDeviceExecutableRule(bool relink)`: emits CUDA device-link stage when required.
- `WriteNvidiaDeviceExecutableRule(...)`: NVIDIA-specific device link rule assembly.
- `WriteExecutableRule(bool relink)`: emits the main executable link rule.
- Key inherited state consumed here:
  - `GeneratorTarget`
  - `LocalGenerator`
  - `GlobalGenerator`
  - `Makefile`
  - `BuildFileStream`
  - `CleanFiles`
  - `TargetNames`
- Important temporary products:
  - `DeviceLinkObject`
  - dependency lists
  - command vectors
  - placeholder-expansion variable sets

## Control Flow
`WriteRuleFiles()` is the orchestration method. It creates the rule file, writes common/object rules and language flags, emits target build rules, then conditionally writes device-link and final link rules. If install requires relinking, it emits a second link rule for that path. Finally it writes link-depend, clean, and dependency-generation rules and closes file streams.

`WriteDeviceExecutableRule(...)` is gated behind `#ifndef CMAKE_BOOTSTRAP` and a runtime `requireDeviceLinking(...)` check. When active, it computes the CUDA device-link object path, emits progress messages, dispatches either Clang device-link handling or `WriteNvidiaDeviceExecutableRule(...)`, and registers a driver rule for the produced object.

`WriteNvidiaDeviceExecutableRule(...)` builds a dependency list, collects CUDA link flags, selects response-file behavior, expands a `CMAKE_CUDA_DEVICE_LINK_EXECUTABLE` rule through `cmRulePlaceholderExpander`, optionally writes a link script to avoid long command lines, prepends a change-directory command, writes the make rule, and records generated files for cleaning.

`WriteExecutableRule(...)` handles the normal executable link. It computes output directories and artifact names, validates that a link language exists, gathers dependencies including any device-link object, appends pre-build/pre-link commands on the non-relink path, constructs linker flags and language flags, chooses rule variables, creates object/library lists with possible response files, expands placeholders, optionally materializes a link script, emits symlink rules when `Output` and `Real` names differ, appends post-build commands, writes the final rule plus a symlink dependency rule, emits the target driver rule, and registers all cleanable artifacts.

## Dependencies
- Generation framework:
  - `cmMakefileTargetGenerator` base class
  - `cmGeneratorTarget`
  - `cmLocalGenerator`, `cmLocalUnixMakefileGenerator3`
  - `cmGlobalUnixMakefileGenerator3`
- Link construction helpers:
  - `cmLinkLineComputer`
  - `cmLinkLineDeviceComputer`
  - `cmRulePlaceholderExpander`
  - `cmGeneratorOptions`
- Platform/artifact support:
  - `cmOSXBundleGenerator`
  - `cmSystemTools`
  - `cmOutputConverter`
- Configuration data from `cmMakefile` and `cmStateSnapshot`.

## Integration Points
- Consumes target metadata from `cmGeneratorTarget` and directory/build context from `cmLocalGenerator` and `cmMakefile`.
- Emits rules into the Unix Makefiles backend, so it is a generator-specific endpoint for target information prepared earlier in configuration.
- Ties into CUDA support by consulting generator-side device-link helpers and makefile variables such as `CMAKE_CUDA_OUTPUT_EXTENSION` and `CMAKE_CUDA_DEVICE_LINK_EXECUTABLE`.
- Uses `cmOSXBundleGenerator` for Apple app-bundle layout before link rule emission.

## Risks
- Link-rule construction is highly conditional: platform, compiler, relink mode, bundle mode, response-file thresholds, export/import library rules, and device-link state all interact.
- Missing or incorrect link language is fatal and stops rule generation for the target.
- Artifact cleanup logic must stay aligned with generated outputs or stale files can remain in build trees.
- Placeholder expansion and shell/path conversion are sensitive areas, especially around link scripts and platform-specific quoting.

## Test/Build Signals
- `#ifndef CMAKE_BOOTSTRAP` marks a real feature split for device linking and some richer generation paths.
- CUDA, Apple bundle, import library, PDB, and relink-before-install branches are all high-value generator tests.
- The explicit use of `WriteMakeRule`, link scripts, and progress echo output provides observable makefile text that can be validated in generator tests.
- Failure to determine link language is an explicit error path worth coverage.
