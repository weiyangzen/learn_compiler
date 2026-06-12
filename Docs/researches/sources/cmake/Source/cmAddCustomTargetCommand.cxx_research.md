# Research: sources/cmake/Source/cmAddCustomTargetCommand.cxx

## Purpose
Implements `add_custom_target()` by parsing an ad-hoc keyword language and lowering it to a utility target plus an optional `cmCustomCommand`.

## Important APIs/Data Structures
- Primary entry point is `cmAddCustomTargetCommand`.
- Exposes or references `cmSystemTools::FileIsFullPath`.
- Exposes or references `cmGeneratorExpression::Find`.
- Exposes or references `cmSystemTools::ConvertToUnixSlashes`.
- Exposes or references `cmSystemTools::CollapseFullPath`.
- Exposes or references `cmGeneratorExpression::IsValidTargetName`.

## Control Flow
After validating the target name and optional `ALL` prefix, the file walks arguments with a local enum-driven parser that separates COMMAND, DEPENDS, BYPRODUCTS, SOURCES, COMMENT, WORKING_DIRECTORY, and job-control fields. It normalizes byproduct and dependency paths, enforces uniqueness and target-name validity, rejects combinations such as BYPRODUCTS without COMMAND or JOB_POOL shadowed by USES_TERMINAL, then constructs `cmCustomCommand` and installs it through `cmMakefile::AddUtilityCommand`.

## Dependencies
- Includes `cmAddCustomTargetCommand.h`.
- Includes `utility`.
- Includes `cm/memory`.
- Includes `cmCustomCommand.h`.
- Includes `cmCustomCommandLines.h`.
- Includes `cmExecutionStatus.h`.
- Includes `cmGeneratorExpression.h`.
- Includes `cmGlobalGenerator.h`.

## Integration Points
Integrated into CMake's command-dispatch layer; it is called with parsed argument vectors and an active `cmExecutionStatus`. Most effects are recorded on the current `cmMakefile` or on logical target/test objects reachable from it. The listed companion file `sources/cmake/Source/cmAddCustomTargetCommand.h` is the closest local implementation/declaration partner.

## Risks
The parser is permissive in some areas and strict in others, so subtle keyword-order changes can alter interpretation. Because custom targets are often used for generated artifacts, incorrect byproduct handling or terminal/job settings can easily break incremental builds.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmAddCustomTargetCommand.cxx` with about 230 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
