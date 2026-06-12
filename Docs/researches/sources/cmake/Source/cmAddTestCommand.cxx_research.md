# Research: sources/cmake/Source/cmAddTestCommand.cxx

## Purpose
Implements `add_test()` in both the historical positional form and the newer `NAME ... COMMAND ...` signature. It creates `cmTest` objects and matching `cmTestGenerator` instances.

## Important APIs/Data Structures
- Primary entry point is `cmAddTestCommandHandleNameMode`.
- Exposes or references `cmAddTestCommand`.
- Depends on `cmExecutionStatus.h` for core behavior.
- Depends on `cmMakefile.h` for core behavior.
- Depends on `cmTest.h` for core behavior.
- Depends on `cmTestGenerator.h` for core behavior.

## Control Flow
The top-level function dispatches to NAME mode when the first token is `NAME`; otherwise it uses the legacy flow. Both paths compute `CMP0178` policy status, validate uniqueness and required fields, collect command/configuration/working-directory data, set old-style vs new-style metadata on the `cmTest`, and register a generator exactly once per test creation.

## Dependencies
- Includes `cmAddTestCommand.h`.
- Includes `algorithm`.
- Includes `cm/memory`.
- Includes `cmExecutionStatus.h`.
- Includes `cmMakefile.h`.
- Includes `cmPolicies.h`.
- Includes `cmStringAlgorithms.h`.
- Includes `cmTest.h`.

## Integration Points
Integrated into CMake's command-dispatch layer; it is called with parsed argument vectors and an active `cmExecutionStatus`. Most effects are recorded on the current `cmMakefile` or on logical target/test objects reachable from it. The listed companion file `sources/cmake/Source/cmAddTestCommand.h` is the closest local implementation/declaration partner.

## Risks
Supporting two signatures plus policy-controlled behavior makes this file easy to regress. Duplicate-test handling, command expansion, and backward-compatibility around old-style tests are the main risk points.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmAddTestCommand.cxx` with about 192 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
