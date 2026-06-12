# Research: sources/cargo/src/cargo/util/network/mod.rs

## Purpose
This file is the root module for Cargo networking utilities. It wires together HTTP, proxy, and retry submodules and defines a few small shared utilities and macros.

## Important APIs/Data Structures
- Declares `http`, `http_async`, `proxy`, and `retry` submodules.
- `LOCALHOST` is a dual-stack localhost address list for ephemeral binding.
- `PollExt<T>` adds `expect(...)` to `std::task::Poll<T>`.
- Macros `try_old_curl!` and `try_old_curl_http2_pipewait!` encapsulate compatibility behavior around older libcurl builds.

## Control Flow
- `PollExt::expect` converts `Poll::Pending` into a panic with caller location, useful in tests or strongly synchronous assertions.
- `try_old_curl!` treats libcurl feature-enablement errors as warnings on macOS but as hard failures elsewhere.
- `try_old_curl_http2_pipewait!` chooses HTTP/2 or HTTP/1.1 based on multiplexing settings and then tries to enable `pipewait`.

## Dependencies
- Uses standard socket and poll types plus `tracing` indirectly through the macros.
- The macros assume curl handle methods from the `curl` crate.

## Integration Points
- `lockserver.rs` uses `LOCALHOST`.
- `http.rs` uses the curl compatibility macros when configuring handles.

## Risks
- The platform asymmetry in the curl macros means macOS may silently run without features that are fatal elsewhere.
- `PollExt::expect` is a panic helper, so misuse in non-test code would be severe.

## Test/Build Signals
This file has no local tests. Its behavior is small and mostly verified through compilation and downstream macro expansion sites.
