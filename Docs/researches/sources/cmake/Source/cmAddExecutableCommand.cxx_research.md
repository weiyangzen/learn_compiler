# Research: sources/cmake/Source/cmAddExecutableCommand.cxx

## Purpose
Implements `add_executable()` including normal, imported, and alias target forms. It is the gatekeeper for executable target creation rules at configure time.

## Important APIs/Data Structures
- Primary entry point is `cmAddExecutableCommand`.
- Exposes or references `cmGeneratorExpression::IsValidTargetName`.
- Exposes or references `cmGlobalGenerator::IsReservedTarget`.
- Depends on `cmExecutionStatus.h` for core behavior.
- Depends on `cmGlobalGenerator.h` for core behavior.
- Depends on `cmMakefile.h` for core behavior.

## Control Flow
The command parses modifier keywords such as `WIN32`, `MACOSX_BUNDLE`, `EXCLUDE_FROM_ALL`, `IMPORTED`, `GLOBAL`, and `ALIAS` before branching into alias handling, imported-target creation, or normal target creation. Each branch validates name legality, reserved-target rules, type compatibility of aliased targets, and uniqueness through `cmMakefile`; the normal path finally collects remaining sources, creates the target, and sets bundle/win32 properties as needed.

## Dependencies
- Includes `cmAddExecutableCommand.h`.
- Includes `cmExecutionStatus.h`.
- Includes `cmGeneratorExpression.h`.
- Includes `cmGlobalGenerator.h`.
- Includes `cmMakefile.h`.
- Includes `cmStateTypes.h`.
- Includes `cmStringAlgorithms.h`.
- Includes `cmTarget.h`.

## Integration Points
Integrated into CMake's command-dispatch layer; it is called with parsed argument vectors and an active `cmExecutionStatus`. Most effects are recorded on the current `cmMakefile` or on logical target/test objects reachable from it. The listed companion file `sources/cmake/Source/cmAddExecutableCommand.h` is the closest local implementation/declaration partner.

## Risks
This code sits on a user-facing command with many signatures, so option-interaction regressions are visible quickly. Alias/imported semantics and name validation are especially sensitive because they affect project-wide target lookup.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmAddExecutableCommand.cxx` with about 167 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
