# Research: sources/cmake/Source/CTest/cmCTestGenericHandler.cxx

## Purpose
Provides the small shared implementation for all CTest handlers: constructor verbosity initialization and forwarding helpers for creating result XML and log files with submit-index support.

## Important APIs/Data Structures
The implementation defines `cmCTestGenericHandler::cmCTestGenericHandler`, the default destructor, `StartResultingXML(...)`, and `StartLogFile(...)`. These methods are thin wrappers around the owning `cmCTest` instance.

## Control Flow
Construction stores the `cmCTest*` and immediately mirrors `GetExtraVerbose()` into the handler’s output mode. Later, derived handlers call `StartResultingXML` or `StartLogFile`, which simply delegate to `cmCTest` while injecting the handler’s `SubmitIndex`.

## Dependencies
This file depends only on `cmCTestGenericHandler.h` and `cmCTest.h`.

## Integration Points
Every concrete handler in this directory inherits these helpers, so this file sits at the bottom of the CTest handler hierarchy. It standardizes how coverage, test, memcheck, submit, and similar handlers open their result artifacts.

## Risks
The implementation is intentionally thin, so the main risk is hidden coupling to `cmCTest` semantics such as submit-index interpretation and verbosity modes.

## Test/Build Signals
Any regression appears indirectly through derived handlers failing to create logs or result XML. Build impact is low because there is almost no logic here.
