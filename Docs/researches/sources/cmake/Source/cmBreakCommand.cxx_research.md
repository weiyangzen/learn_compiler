# Research: sources/cmake/Source/cmBreakCommand.cxx

## Purpose
Implements the `break()` language command. It is a small control-flow primitive that only makes sense inside loop blocks.

## Important APIs/Data Structures
- Primary entry point is `cmBreakCommand`.
- Depends on `cmExecutionStatus.h` for core behavior.
- Depends on `cmMakefile.h` for core behavior.

## Control Flow
The function first checks `cmMakefile::IsLoopBlock()` and emits a fatal error if `break()` appears outside `foreach()` or `while()`. It then marks break as invoked on the execution status and rejects any extra arguments.

## Dependencies
- Includes `cmBreakCommand.h`.
- Includes `cmExecutionStatus.h`.
- Includes `cmMakefile.h`.
- Includes `cmMessageType.h`.

## Integration Points
Integrated into CMake's command-dispatch layer; it is called with parsed argument vectors and an active `cmExecutionStatus`. Most effects are recorded on the current `cmMakefile` or on logical target/test objects reachable from it. The listed companion file `sources/cmake/Source/cmBreakCommand.h` is the closest local implementation/declaration partner.

## Risks
Ordering matters slightly because the function sets break-invoked state before checking extra arguments. More broadly, any mismatch with loop-block bookkeeping elsewhere would make control-flow diagnostics confusing.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBreakCommand.cxx` with about 32 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
