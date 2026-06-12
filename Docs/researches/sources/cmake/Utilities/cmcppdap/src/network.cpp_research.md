# Research: sources/cmake/Utilities/cmcppdap/src/network.cpp

## Purpose
This file implements the socket-based server factory and client connect helper for `cmcppdap` networking.

## Important APIs/Data Structures
- Anonymous `Impl : dap::net::Server`
  - `start(port, onConnect, onError)`
  - `start(address, port, onConnect, onError)`
  - `stop()`
  - private `stopWithLock()`, `isRunning()`
- Public exports:
  - `Server::create()`
  - `connect(addr, port, timeoutMillis)`

## Control Flow
1. `start()` acquires a mutex, stops any prior server instance, and opens a listening `Socket`.
2. If opening fails, it reports through `onError` and returns `false`.
3. On success it spawns a thread that repeatedly calls `accept()`.
4. Each accepted connection invokes `onConnect(rw)` immediately on the accept thread.
5. `stop()` closes the socket, flips the atomic `stopped` flag, and joins the accept thread.

## Dependencies
- `dap/network.h`
- `socket.h`
- `<atomic>`, `<mutex>`, `<string>`, `<thread>`

## Integration Points
- [network_test.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/network_test.cpp) validates repeated start/stop and client/server data exchange.
- Accepted connections are returned as `ReaderWriter` objects, allowing direct reuse by content-stream and session layers.

## Risks
- `onConnect` executes on the accept loop thread; long-running handlers can stall acceptance of new clients.
- `start()` implicitly stops and replaces any currently running server, which is convenient but can surprise callers expecting an error on duplicate start.
- `onError` for failed `accept()` is suppressed once shutdown begins, so some transient socket failure causes can be hard to distinguish from normal stop.

## Test/Build Signals
- [network_test.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/network_test.cpp) directly covers connection acceptance, round-trip traffic, and idempotent stop/restart behavior.
