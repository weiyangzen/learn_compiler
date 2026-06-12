# Research: sources/cmake/Source/cmAddLibraryCommand.cxx

## Purpose
Implements `add_library()` across STATIC/SHARED/MODULE/OBJECT/INTERFACE/UNKNOWN, imported, alias, and symbolic forms. It is one of the central target-creation entry points in CMake's language layer.

## Important APIs/Data Structures
- Primary entry point is `cmAddLibraryCommand`.
- Exposes or references `cmGeneratorExpression::IsValidTargetName`.
- Exposes or references `cmGlobalGenerator::IsReservedTarget`.
- Exposes or references `cmSystemTools::SetFatalErrorOccurred`.
- Depends on `cmDiagnostics.h` for core behavior.
- Depends on `cmExecutionStatus.h` for core behavior.

## Control Flow
The parser begins with a default type derived from `BUILD_SHARED_LIBS` and then consumes a long sequence of type and modifier keywords. It branches into special handling for interface libraries, aliases, imported/global imports, and symbolic targets, validates target names and policy-sensitive cases such as unsupported shared libraries under `CMP0164`, then ultimately delegates to makefile target-creation helpers. The file also sets or checks properties tied to library kind, global visibility, and alias legality.

## Dependencies
- Includes `cmAddLibraryCommand.h`.
- Includes `cmDiagnostics.h`.
- Includes `cmExecutionStatus.h`.
- Includes `cmGeneratorExpression.h`.
- Includes `cmGlobalGenerator.h`.
- Includes `cmMakefile.h`.
- Includes `cmMessageType.h`.
- Includes `cmPolicies.h`.

## Integration Points
Integrated into CMake's command-dispatch layer; it is called with parsed argument vectors and an active `cmExecutionStatus`. Most effects are recorded on the current `cmMakefile` or on logical target/test objects reachable from it. The listed companion file `sources/cmake/Source/cmAddLibraryCommand.h` is the closest local implementation/declaration partner.

## Risks
This file has a large semantic surface and several policy gates, so small behavioral changes can ripple into target modeling, dependency propagation, or generated linker rules. Platform capability checks and alias/imported validation are particularly brittle areas.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmAddLibraryCommand.cxx` with about 333 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
