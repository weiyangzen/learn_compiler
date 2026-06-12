# Research: sources/cmake/Source/cmBuildCommand.cxx

## Purpose
Implements the historical `build_command()` helper that synthesizes a command line for invoking the current generator's build tool. It supports both the legacy two-argument form and the newer keyword form.

## Important APIs/Data Structures
- Primary entry point is `cmBuildCommand`.
- Exposes or references `cmSystemTools::GetEnv`.
- Exposes or references `MainSignature`.
- Exposes or references `TwoArgsSignature`.
- Depends on `cmDiagnostics.h` for core behavior.
- Depends on `cmExecutionStatus.h` for core behavior.

## Control Flow
The dispatcher chooses the two-argument compatibility path only when exactly two arguments are present; otherwise it enters the main keyword parser. The main form records an output variable, parses `CONFIGURATION`, `PROJECT_NAME`, `TARGET`, and `PARALLEL_LEVEL`, computes a default configuration from `CMAKE_CONFIG_TYPE` or `Release`, warns that `PROJECT_NAME` is ignored, and then calls `cmGlobalGenerator::GenerateCMakeBuildCommand` before storing the result in the makefile.

## Dependencies
- Includes `cmBuildCommand.h`.
- Includes `cmDiagnostics.h`.
- Includes `cmExecutionStatus.h`.
- Includes `cmGlobalGenerator.h`.
- Includes `cmMakefile.h`.
- Includes `cmStateTypes.h`.
- Includes `cmStringAlgorithms.h`.
- Includes `cmSystemTools.h`.

## Integration Points
Integrated into CMake's command-dispatch layer; it is called with parsed argument vectors and an active `cmExecutionStatus`. Most effects are recorded on the current `cmMakefile` or on logical target/test objects reachable from it. The listed companion file `sources/cmake/Source/cmBuildCommand.h` is the closest local implementation/declaration partner.

## Risks
The command's main job is compatibility, so regressions tend to appear as changed generated command lines or broken legacy behavior. Default-configuration selection is also surprisingly user-visible.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBuildCommand.cxx` with about 139 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
