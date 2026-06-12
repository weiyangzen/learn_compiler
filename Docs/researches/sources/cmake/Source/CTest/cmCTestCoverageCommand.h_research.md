# Research: sources/cmake/Source/CTest/cmCTestCoverageCommand.h

## Purpose
Declares the `ctest_coverage` script command adapter.

## Important APIs/Data Structures
- Inherits from `cmCTestHandlerCommand`.
- Nested `CoverageArguments` extends `HandlerArguments` with optional `Labels`.
- Overrides `GetName()`, `InitializeHandler(...)`, and `InitialPass(...)`.

## Control Flow
The header indicates the standard handler-command lifecycle: parse script arguments, initialize a specific handler, and let the inherited framework execute it.

## Dependencies
- `cmCTestHandlerCommand`.
- `cmArgumentParserTypes` and `cm::optional` support for `LABELS`.

## Integration Points
- Exposes the `ctest_coverage` command in the script interpreter.
- Defines the public argument contract for label-based coverage filtering.

## Risks
- The command surface is small, so behavior changes inside the handler are not visible here but still affect script compatibility.
- Optional maybe-empty label semantics can be subtle for callers if not documented consistently elsewhere.

## Test/Build Signals
Validation should cover parsing of the `LABELS` argument, handler initialization, and compatibility with the generic handler-command framework.
