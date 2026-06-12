# Research: sources/cmake/Tests/CMakeLib/testDebuggerThread.cxx

## Purpose
Checks stack-frame formatting rules exposed by `cmDebuggerThread`, especially function-name rendering with optional parameters, parameter values, and line numbers.

## Important APIs/Data Structures
- Helper `testStackFrameFunctionName(...)`.
- Test functions `testStackFrameNoFormatting`, `testStackFrameFormatParameters`, `testStackFrameFormatParameterValues`, `testStackFrameFormatLine`.
- `cmDebuggerThread` and `cmListFileFunction`.

## Control Flow
- Builds stack-frame scenarios from listfile functions and formatting options.
- Verifies the produced frame names under different formatting policies.
- Aggregates the checks via `runTests()` in `testDebuggerThread`.

## Dependencies
- Includes `cmDebuggerThread.h`, `cmListFileCache.h`, cppdap optional/protocol/types headers, and `testCommon.h`.

## Integration Points
- Ensures debugger UI consumers receive stable, informative stack-frame labels when inspecting executing CMake code.

## Risks
- Formatting tests are sensitive to minor presentation changes.
- Without testing complete DAP sessions, this file focuses narrowly on frame-name generation rather than full thread behavior.

## Test/Build Signals
- Debugger-enabled aggregated test with several focused formatting cases.
