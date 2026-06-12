# Research: sources/cmake/Source/cmQtAutoGenInitializer.cxx

## Purpose
This file implements the per-target generator-time brain of CMake's Qt autogen system. It translates one `cmGeneratorTarget` plus CMake/Qt policy state into concrete build graph objects, generated-source registrations, and JSON metadata files that the runtime tools `cmake_autogen` and `cmake_autorcc` later consume.

## Important APIs/Data Structures
- `cmQtAutoGenInitializer` constructor captures target context, Qt version, enabled generators, and multi-config graph policy such as `UseBetterGraph`.
- Initialization stages:
  - `InitCustomTargets()`
  - `InitMoc()`
  - `InitUic()`
  - `InitRcc()`
  - `InitScanFiles()`
  - `InitAutogenTarget()`
  - `InitRccTargets()`
- Setup stages:
  - `SetupCustomTargets()`
  - `SetupWriteAutogenInfo()`
  - `SetupWriteRccInfo()`
- Core data structures:
  - `AutogenTarget` stores autogen target name, dependencies, generated-file lists, settings file paths, parse cache paths, and per-source scan results.
  - `Moc`, `Uic`, and `Rcc` store tool-specific executable paths, options, include/define state, search paths, output files, and discovered `.qrc` units.
  - Local `InfoWriter` serializes the runtime JSON contract.
  - Helpers like `SearchPathSanitizer`, `StaticLibraryCycle`, and `GetParallelCPUCount()` encapsulate nontrivial preprocessing.

## Control Flow
- `InitCustomTargets()` is the main orchestration pass. It resolves multi-config state, verbosity, target folder placement, policy handling for `CMP0071` and `CMP0100`, common autogen directories, and generator-specific settings.
- Tool-specific init methods derive executable paths, includes, defines, search paths, `rcc` feature flags, and generator-expression aware config strings.
- `InitScanFiles()` walks target sources plus makefile source-file state to:
  - classify headers/sources for moc/uic
  - discover adjacent private/default headers
  - collect `.ui` files and per-file options
  - collect `.qrc` files and per-file `AUTORCC_OPTIONS`
  - enforce `SKIP_AUTOGEN`, `SKIP_AUTOMOC`, `SKIP_AUTOUIC`, `SKIP_AUTORCC`
  - emit policy warnings for generated files and `.hh` handling
- `InitAutogenTarget()` chooses between PRE_BUILD and utility-target models, decides whether depfiles are supported, creates timestamp targets for better graph support, and wires dependencies from origin targets, linked libraries, generated files, moc/uic executables, and global autogen aggregates.
- `InitRccTargets()` creates either standalone autorcc helper targets or output custom commands for each qrc input.
- `SetupWriteAutogenInfo()` and `SetupWriteRccInfo()` serialize the final execution contract into JSON files consumed by runtime generators.

## Dependencies
- Heavy integration with CMake's generator model: `cmGeneratorTarget`, `cmLocalGenerator`, `cmGlobalGenerator`, `cmSourceFile`, `cmTarget`, `cmMakefile`, `cmState`, `cmPolicies`.
- Consumes shared helpers and config-string types from `cmQtAutoGen` and `cmQtAutoGenGlobalInitializer`.
- Uses JSON (`cm3p/json`) for info-file emission.
- Uses compiler and link metadata services such as `GetIncludeDirectoriesImplicit`, `GetTargetDefines`, `GetLinkImplementationLibraries`, and `cmStandardLevelResolver`.

## Integration Points
- Writes `AutogenInfo.json`, `AutogenUsed*.txt`, `ParseCache*.txt`, and `AutoRcc_*_Info.json`, which are the stable handoff to runtime autogen executables.
- Registers generated source files back onto the original target and source groups, including autogen include directories and unity-build exclusions.
- Adds utility targets, pre-build commands, custom commands, timestamp files, depfiles, and order-only dependency targets directly to the generated build graph.
- Propagates folder organization and build-cleanup state into IDE-facing targets and generated-file cleanup lists.

## Risks
- This file is policy-sensitive and generator-sensitive; Visual Studio, Ninja, Xcode, multi-config, cross-config, and Qt version branches all change graph shape.
- A large amount of behavior is encoded in generated file names and generator expressions; subtle changes can break incremental builds or multi-config correctness.
- `InitScanFiles()` mixes target-local and makefile-global source inspection for historical compatibility, which increases surprise and makes filtering bugs costly.
- `AUTOGEN_BETTER_GRAPH_MULTI_CONFIG` defaults based on Qt version, so upgrades can silently switch build-graph behavior.
- The info-file schema is hand-maintained; runtime generators must stay lockstep compatible.

## Test/Build Signals
- Numerous author diagnostics and policy warnings expose malformed properties, deprecated relaxed mode, invalid parallel values, and path errors.
- The code explicitly records depfiles, timestamp files, settings files, and parse caches, showing that incremental correctness is a primary concern.
- `GetQtVersion(...)` and `GetQtExecutable(...)` are failure gates that prevent target setup when the Qt toolchain cannot be resolved.
