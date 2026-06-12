# Research: sources/cargo/src/cargo/util/lockserver.rs

## Purpose
This module implements a TCP-based named lock server/client used to coordinate mutually exclusive operations across multiple Cargo-related processes, with automatic release when a client disconnects or dies.

## Important APIs/Data Structures
- `LockServer` owns a `TcpListener`, per-name client state, and a shutdown flag.
- `LockServerStarted` is the running-server handle returned by `start()`.
- `LockServerClient` represents a held lock on the client side.
- `ServerClient` tracks one named lock queue with a worker thread and `Arc<Mutex<(bool, Vec<TcpStream>)>>`.

## Control Flow
- `LockServer::new` binds to `crate::util::network::LOCALHOST` and stores the chosen local address.
- `start` spawns the accept loop on a background thread.
- Each incoming connection writes a lock name line; the server either enqueues the client behind an existing holder or spawns a dedicated per-name thread.
- The per-name thread grants ownership by writing one byte to the next queued client, then waits for EOF to know the client released or died.
- Dropping `LockServerStarted` sets `done`, wakes the listener with a self-connect, and joins the server thread.

## Dependencies
- Uses `std::net::{TcpListener, TcpStream}`, mutex/atomic/thread primitives, and `anyhow::Context`.
- Depends on `network::LOCALHOST` for dual-stack localhost binding candidates.

## Integration Points
- The module comment says it is used by the main `cargo fix` process to serialize work on a per-crate or per-entry-point basis.
- Re-exported from `util/mod.rs`.

## Risks
- Lock ordering is FIFO per named queue, but queue storage uses `Vec::remove(0)`, which is O(n) and acceptable only for small queues.
- The protocol is intentionally simple and unauthenticated; it assumes localhost trust and same-user processes.
- A malformed client name read or early disconnect is silently dropped.

## Test/Build Signals
This file has no local unit tests. Its primary correctness signal is the very small protocol surface and the use of EOF-based automatic release.
