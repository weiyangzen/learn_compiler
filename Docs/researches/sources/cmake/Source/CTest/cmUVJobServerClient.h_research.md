# Research: sources/cmake/Source/CTest/cmUVJobServerClient.h

## Purpose
Declares the public jobserver client interface used by libuv-based CTest scheduling code.

## Important APIs/Data Structures
- Public APIs are intentionally minimal: `RequestToken`, `ReleaseToken`, `GetHeldTokens`, `GetNeedTokens`, and static `Connect`.
- The interface documents the implicit-token model inherited from GNU make jobserver semantics and hides implementation details behind the opaque nested `Impl` class.

## Control Flow
- A caller attempts `Connect`, then requests and releases tokens asynchronously while the provided callbacks drive actual work scheduling.

## Dependencies
- Depends on libuv, `cm::optional`, `std::function`, and `std::unique_ptr`.

## Integration Points
- Integrated wherever CTest wants to respect an ambient jobserver rather than inventing its own concurrency limit in isolation.

## Risks
- The interface assumes asynchronous callback-driven scheduling; synchronous callers need additional coordination layers.
- Platform support differences are exposed as a missing connection rather than a richer capability query.

## Test/Build Signals
- Signal is whether callers can obtain a connected client and observe token callbacks during parallel execution.
