# Research: sources/cmake/Tests/CMakeLib/testDebuggerBreakpointManager.cxx

## Purpose
Validates breakpoint registration, deferred verification, source-load ordering, and case-mismatch behavior in `cmDebuggerBreakpointManager`.

## Important APIs/Data Structures
- Static source path constants keyed by platform.
- Test cases: `testHandleBreakpointRequestBeforeFileIsLoaded`, `testHandleBreakpointRequestAfterFileIsLoaded`, `testSourceFileLoadedAfterHandleBreakpointRequest`, `testBreakpointCaseMismatch_SourceLoadedFirst`, `testBreakpointCaseMismatch_BreakpointsSetFirst`, `testGetBreakpoints_CaseMismatch`.
- `TempDirGuard` cleanup helper.
- `cmListFileFunction` forward declaration plus listfile helpers from `testDebugger.h`.

## Control Flow
- Builds synthetic listfile functions and breakpoint requests to exercise both “breakpoints first” and “source loaded first” flows.
- Verifies returned breakpoint verification state and later updates when files are loaded.
- Uses temporary directories and mixed-case paths to test case-normalization behavior on source paths.
- Aggregates all scenarios through `testDebuggerBreakpointManager()`.

## Dependencies
- Includes `cmDebuggerBreakpointManager.h`, `cmDebuggerSourceBreakpoint.h`, cppdap protocol/session headers, `testCommon.h`, and `testDebugger.h`.

## Integration Points
- Connects parsed CMake listfiles with debugger source-breakpoint management exposed over DAP.
- Case-mismatch coverage is important for cross-platform editor integration where path casing may differ from on-disk forms.

## Risks
- Filesystem case-sensitivity differences can complicate expectations across platforms.
- Temporary-directory and path-based tests may become brittle if normalization logic is intentionally revised.

## Test/Build Signals
- Debugger-enabled aggregated test.
- The mix of preloaded/deferred and case-mismatch scenarios suggests this manager has meaningful stateful behavior beyond simple lookup.
