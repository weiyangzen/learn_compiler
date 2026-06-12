# Research: sources/cmake/Source/cmCMakeLanguageCommand.cxx

## Purpose
Implements the multi-mode `cmake_language()` command, including EXIT, CALL, DEFER, EVAL, dependency-provider registration, log-level queries, and experimental-feature queries. It is a language control surface rather than a normal build-graph mutator.

## Important APIs/Data Structures
- Primary entry point is `cmCMakeLanguageCommandCALL`.
- Exposes or references `Defer`.
- Exposes or references `cmSystemTools::SetFatalErrorOccurred`.
- Exposes or references `cmSystemTools::LowerCase`.
- Exposes or references `cmake::LogLevelToString`.
- Exposes or references `cmExperimental::FeatureByName`.

## Control Flow
The top-level function incrementally expands arguments to avoid over-expanding CALL payloads, then branches by subcommand. CALL validates disallowed flow-control commands and either executes a synthesized `cmListFileFunction` immediately or schedules it through DEFER bookkeeping; DEFER additionally supports cancel/get-id/get-call operations against per-directory deferred-call state. Other branches evaluate inline code strings, register dependency providers only during the top-level project include window, surface the current message log level, or expose whether an experimental feature is enabled.

## Dependencies
- Includes `cmCMakeLanguageCommand.h`.
- Includes `algorithm`.
- Includes `array`.
- Includes `cstddef`.
- Includes `string`.
- Includes `utility`.
- Includes `cm/optional`.
- Includes `cm/string_view`.

## Integration Points
Integrated into CMake's command-dispatch layer; it is called with parsed argument vectors and an active `cmExecutionStatus`. Most effects are recorded on the current `cmMakefile` or on logical target/test objects reachable from it. The listed companion file `sources/cmake/Source/cmCMakeLanguageCommand.h` is the closest local implementation/declaration partner.

## Risks
This file mixes meta-execution, deferred execution, and global configuration hooks, so small parsing mistakes can have far-reaching effects. Deferred-call identity rules and dependency-provider timing restrictions are especially easy to break.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmCMakeLanguageCommand.cxx` with about 579 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
