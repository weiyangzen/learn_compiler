# Research: sources/cmake/Utilities/cmcppdap/src/network_test.cpp

## Purpose
This file is the integration test for the socket server/client layer exposed by `network.cpp`.

## Important APIs/Data Structures
- Local helpers `write()` and `read()` implement null-terminated test messages over `Reader`/`Writer`.
- `dap::Chan<bool> done` coordinates between the test thread and server callbacks.
- Tests:
  - `ClientServer`
  - `ServerRepeatStopAndRestart`

## Control Flow
1. `ClientServer` starts a server, connects five clients sequentially, and checks request/response exchange for each connection.
2. The server callback reads `"client to server"`, writes `"server to client"`, and signals completion through the channel.
3. `ServerRepeatStopAndRestart` verifies repeated `stop()` calls are safe, then restarts the same server instance and repeats the message exchange.

## Dependencies
- `dap/network.h`, `dap/io.h`
- `chan.h`
- GoogleTest/GoogleMock
- `<chrono>`, `<thread>`

## Integration Points
- Validates the `net::Server` implementation and `connect()` helper.
- Demonstrates that network transports satisfy the generic stream contract needed by higher protocol layers.

## Risks
- Tests use a fixed port `19021`, which can collide with other processes in shared CI or developer environments.
- Coverage is functional but narrow: it does not test concurrent clients, connection timeouts, or error callbacks under real socket failure.

## Test/Build Signals
- Direct end-to-end verification of the networking subset.
- Also indirectly confirms `Chan` and stream abstractions work correctly across real sockets.
