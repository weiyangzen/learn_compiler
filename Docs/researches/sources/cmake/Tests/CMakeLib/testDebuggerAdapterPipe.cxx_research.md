# Research: sources/cmake/Tests/CMakeLib/testDebuggerAdapterPipe.cxx

## Purpose
Exercises debugger adapter communication over actual pipe-based transport, including abrupt client disconnect handling.

## Important APIs/Data Structures
- Test functions `testProtocolWithPipes()` and `testProtocolWithPipesAbruptDisconnect()`.
- cppdap session/IO types and local helper threading around the transport.
- `cmDebuggerAdapter` and `cmDebuggerProtocol`.

## Control Flow
- Establishes a pipe-backed adapter/client setup instead of the fully in-memory connection used by `testDebuggerAdapter.cxx`.
- Runs a normal DAP initialization/configuration flow in `testProtocolWithPipes()`.
- Runs a disconnect/error scenario in `testProtocolWithPipesAbruptDisconnect()` to confirm the adapter handles broken transport cleanly.
- `testDebuggerAdapterPipe()` aggregates the two checks.

## Dependencies
- Includes chrono/thread/future support, cppdap headers, debugger headers, `testCommon.h`, and `testDebugger.h`.

## Integration Points
- Complements the local adapter test by validating behavior closer to the real transport path used by external debugger clients.

## Risks
- Pipe timing and synchronization create more flake potential than in-memory tests.
- Abrupt-disconnect handling is inherently race-prone, so environment-specific timing can matter.

## Test/Build Signals
- Debugger-enabled aggregated test.
- Presence of a dedicated abrupt-disconnect test indicates transport robustness is a required contract.
