# Research: sources/cmake/Tests/CMakeLib/testDebuggerAdapter.cxx

## Purpose
Tests the in-process debugger adapter’s DAP handshake and thread-event handling using an in-memory local connection.

## Important APIs/Data Structures
- `DebuggerLocalConnection : cmDebugger::cmDebuggerConnection`.
- `dap::Session` from cppdap.
- Helper `runTest(std::function<bool(dap::Session&)> onThreadExitedEvent)`.
- Test entry points `testBasicProtocol()` and `testThreadsRequestAfterThreadExitedEvent()`.

## Control Flow
- Implements a fake debugger connection backed by `dap::pipe()` endpoints.
- `runTest()` performs the adapter/client handshake, drives initialize/launch/configuration sequencing, and allows a callback to inspect behavior after the thread-exited event.
- `testBasicProtocol()` validates the normal path.
- `testThreadsRequestAfterThreadExitedEvent()` specifically checks protocol behavior when the client asks for threads after receiving an exit event.
- The main test entry runs both via `runTests()`.

## Dependencies
- Includes `cmDebuggerAdapter.h`, `cmDebuggerProtocol.h`, `cmVersionConfig.h`, cppdap headers, `testCommon.h`, and `testDebugger.h`.

## Integration Points
- Connects CMake’s debugger adapter layer to DAP session semantics without OS pipe dependencies.
- Exercises compatibility assumptions in the adapter protocol surface exposed to IDE clients.

## Risks
- Timing- and ordering-sensitive protocol tests can become flaky if adapter threading changes.
- In-memory transport may not expose issues that only occur on real pipe/socket implementations.

## Test/Build Signals
- Built only when debugger support is enabled.
- Covers both nominal protocol flow and a post-exit edge case.
