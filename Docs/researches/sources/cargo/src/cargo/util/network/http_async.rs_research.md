# Research: sources/cargo/src/cargo/util/network/http_async.rs

## Purpose
This module provides Cargo's async-capable HTTP client by running curl multi-handle transfers on a dedicated worker thread and exposing both blocking and async request interfaces.

## Important APIs/Data Structures
- `Client` owns the worker channel, thread handle, shared `HandleConfiguration`, and aggregate download stats.
- `WorkerServer` drives a `curl::multi::Multi` event loop and tracks active handles by token.
- `Collector` implements `curl::easy::Handler` to gather response bodies, headers, request uploads, debug traces, and download-progress accounting.
- `Error` distinguishes `Multi`, `Easy`, `TooSlow`, and `BadHeader` failures.
- `ResponsePartsExtensions` exposes `client_ip()` and `effective_url()` on completed responses.

## Control Flow
- `Client::new` spawns the worker thread and passes it timeout and multiplexing configuration.
- `request_helper` converts an `http::Request<Vec<u8>>` into an `Easy2<Collector>`, configures method-specific curl flags, installs headers, and enables redirect following plus progress reporting.
- `request_blocking` performs a request immediately on the caller thread; `request` queues it to the worker and awaits a oneshot response.
- `WorkerServer::worker_loop` repeatedly drains queued work, calls `multi.perform`, collects completed messages, enforces an aggregate low-speed timeout window, and backs off `multi.wait` exponentially while still remaining responsive to newly queued requests.
- `Collector` accumulates body bytes, parses headers safely, streams request bodies for uploads, emits debug traces when enabled, and maintains global `dl_remaining` / `dl_transferred` counters.
- `process_response` inserts effective URL and client IP metadata into the response extensions before returning it.

## Dependencies
- Uses `curl` easy/multi APIs, `futures::channel::oneshot`, `portable_atomic`, `tracing`, and `HandleConfiguration` / `HttpTimeout` from `network/http.rs`.

## Integration Points
- `errors.rs` consumes `ResponsePartsExtensions` when building `HttpNotSuccessful` from async responses.
- `network/retry.rs` treats `http_async::Error::TooSlow` and some wrapped curl errors as spurious.
- Progress-aware callers can sample `Client::bytes_pending()` for download backlog.

## Risks
- The worker is a single-threaded bottleneck for all async HTTP requests owned by a client.
- Low-speed timeout is enforced across aggregate transferred bytes, not per request.
- `BadHeader` rejects non-UTF8 header values when constructing outgoing request headers.
- Channel closure or worker failure causes outstanding requests to fail en masse.

## Test/Build Signals
This file has no local unit tests. Its main assurance comes from tight coupling to `network/retry.rs`, `errors.rs`, and the curl-based transport configuration shared with `http.rs`.
