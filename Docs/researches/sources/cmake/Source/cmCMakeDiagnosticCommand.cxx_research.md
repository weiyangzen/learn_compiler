# Research: sources/cmake/Source/cmCMakeDiagnosticCommand.cxx

## Purpose
Implements the internal `cmake_diagnostic()` command family for setting, promoting, demoting, querying, pushing, and popping diagnostic actions on a `cmMakefile`.

## Important APIs/Data Structures
- Primary entry point is `cmCMakeDiagnosticCommand`.
- Exposes or references `cmDiagnostics::GetDiagnosticAction`.
- Exposes or references `cmDiagnostics::GetDiagnosticCategory`.
- Exposes or references `cmDiagnostics::GetActionString`.
- Exposes or references `HandleAlterMode`.
- Exposes or references `HandleGetMode`.

## Control Flow
The top-level dispatcher branches on the first argument into SET/PROMOTE/DEMOTE/GET/PUSH/POP modes. Alter modes validate argument count plus optional recurse flags, map category/action strings through `cmDiagnostics`, and then invoke a member-function pointer on `cmMakefile`; GET resolves one category and stores the current action string in a variable, while PUSH/POP manage diagnostic scope stacks.

## Dependencies
- Includes `cmCMakeDiagnosticCommand.h`.
- Includes `cm/optional`.
- Includes `cmext/string_view`.
- Includes `cmDiagnostics.h`.
- Includes `cmExecutionStatus.h`.
- Includes `cmMakefile.h`.
- Includes `cmStringAlgorithms.h`.

## Integration Points
Integrated into CMake's command-dispatch layer; it is called with parsed argument vectors and an active `cmExecutionStatus`. Most effects are recorded on the current `cmMakefile` or on logical target/test objects reachable from it. The listed companion file `sources/cmake/Source/cmCMakeDiagnosticCommand.h` is the closest local implementation/declaration partner.

## Risks
The file is mostly about validation and routing, so the main risk is inconsistent category/action parsing or incorrect recurse defaults. Because it changes diagnostic severity, mistakes can hide or over-promote warnings elsewhere.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmCMakeDiagnosticCommand.cxx` with about 130 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
