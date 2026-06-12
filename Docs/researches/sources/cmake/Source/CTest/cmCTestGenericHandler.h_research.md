# Research: sources/cmake/Source/CTest/cmCTestGenericHandler.h

## Purpose
Defines the common abstract base class for CTest handlers.

## Important APIs/Data Structures
The main virtual surface is `ProcessHandler()` plus optional `PopulateCustomVectors(cmMakefile*)`. Shared configuration setters include `SetVerbose`, `SetSubmitIndex`, `SetAppendXML`, `SetQuiet`, `SetTestLoad`, and `SetCMakeInstance`. Protected helpers `StartResultingXML` and `StartLogFile` encapsulate common artifact creation.

## Control Flow
Derived handlers are expected to receive configuration through the setter methods, optionally populate custom vectors from a makefile, and then execute their concrete `ProcessHandler()` implementation. The base class also stores quiet/append/load flags and handler verbosity used during execution.

## Dependencies
The header depends on `cmCTest.h` and `cmSystemTools.h` because it stores a `cmCTest*` and uses `cmSystemTools::OutputOption` as part of its state.

## Integration Points
This is the base type produced by command classes like `cmCTestHandlerCommand`. It is the point where generic command setup hands off to specialized coverage, test, memcheck, or submit logic.

## Risks
The base class mixes configuration for several handler concerns in one mutable object, so ordering of setter calls matters. Because `ProcessHandler()` is pure virtual and there is no stronger lifecycle guard, misuse by a new handler implementation can surface only at runtime.

## Test/Build Signals
Build signals come from vtable compatibility and the presence of all required overrides in derived classes. Runtime signals come from whether derived handlers create logs/XML correctly after command-layer initialization.
