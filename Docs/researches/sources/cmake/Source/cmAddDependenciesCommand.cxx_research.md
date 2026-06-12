# Research: sources/cmake/Source/cmAddDependenciesCommand.cxx

## Purpose
Implements `add_dependencies()` for logical targets. It validates that the first argument names a real non-alias target and then attaches utility/codegen dependencies to it.

## Important APIs/Data Structures
- Primary entry point is `cmAddDependenciesCommand`.
- Depends on `cmExecutionStatus.h` for core behavior.
- Depends on `cmMakefile.h` for core behavior.
- Depends on `cmTarget.h` for core behavior.

## Control Flow
The command first rejects empty argument lists, then checks alias and existence constraints through `cmMakefile`. For an existing target it skips the first argument and iterates the remaining names, calling `cmTarget::AddUtility` and `cmTarget::AddCodegenDependency` for each dependency; otherwise it emits a detailed fatal message about valid target kinds.

## Dependencies
- Includes `cmAddDependenciesCommand.h`.
- Includes `cmExecutionStatus.h`.
- Includes `cmMakefile.h`.
- Includes `cmMessageType.h`.
- Includes `cmRange.h`.
- Includes `cmStringAlgorithms.h`.
- Includes `cmTarget.h`.

## Integration Points
Integrated into CMake's command-dispatch layer; it is called with parsed argument vectors and an active `cmExecutionStatus`. Most effects are recorded on the current `cmMakefile` or on logical target/test objects reachable from it. The listed companion file `sources/cmake/Source/cmAddDependenciesCommand.h` is the closest local implementation/declaration partner.

## Risks
Alias targets and missing targets are diagnosed here, but the file assumes the dependency names themselves are meaningful elsewhere in the build graph. Because it mutates both utility and code-generation dependency state, regressions here can affect scheduling in multiple subsystems.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmAddDependenciesCommand.cxx` with about 51 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
