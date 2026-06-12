# Research: sources/cmake/Tests/CMakeLib/testDebuggerNamedPipe.cxx

## Purpose
Standalone integration test that launches `cmake --debugger --debugger-pipe ...`, connects as a DAP client over a named pipe, drives the minimum debugger handshake, and validates returned protocol messages.

## Important APIs/Data Structures
- `sendCommands(...)` helper that frames DAP JSON with `Content-Length`.
- `runTest(int argc, char* argv[])`.
- Platform-specific `cmDebuggerPipeClient` implementation via `cmDebuggerWindowsPipeConnection.h` or `cmDebuggerPosixPipeConnection.h`.
- Regex validation using `cmsys::RegularExpression`.

## Control Flow
- Parses project-mode or script-mode command-line usage.
- Chooses a named-pipe identifier, hashing on Windows and using a deterministic name on non-Windows based on mode.
- Spawns a client thread that retries pipe connection, sends `initialize`, `launch`, and `configurationDone`, waits for an `exitCode` marker, sends `disconnect`, and captures all debugger responses.
- Runs the requested CMake command with debugger flags through `cmSystemTools::RunSingleCommand`.
- After join, validates the aggregated response stream against regexes for expected DAP events/responses.
- Wraps execution in exception handling from `main()`.

## Dependencies
- Includes cppdap IO, regular expressions, `cmSystemTools`, and platform-specific debugger pipe client headers.

## Integration Points
- Ties together the real CMake executable, debugger pipe transport, DAP message framing, and sample project/script fixtures from `DebuggerSample`.
- Registered by `Tests/CMakeLib/CMakeLists.txt` in both project and script modes.

## Risks
- This is timing-sensitive and retries connection up to 10 seconds; slow environments can still be marginal.
- Uses regex matching on the full response stream, so protocol output reformatting can break the test even if semantics remain valid.

## Test/Build Signals
- Built as its own executable `testDebuggerNamedPipe`.
- CTest registers separate `CMakeLib.testDebuggerNamedPipe-Project` and `-Script` cases with a 300-second timeout.
