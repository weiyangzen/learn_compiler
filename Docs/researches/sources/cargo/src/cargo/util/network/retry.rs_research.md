# Research: sources/cargo/src/cargo/util/network/retry.rs

## Purpose
This module implements Cargo's retry policy for transient network failures, including backoff, jitter, and HTTP `Retry-After` support.

## Important APIs/Data Structures
- `Retry<'a> { gctx, retries, max_retries }` tracks retry state.
- `RetryResult<T>` distinguishes success, terminal error, and "retry after N ms".
- `with_retry` is the high-level convenience wrapper.
- `maybe_spurious` classifies errors from curl, git, async HTTP, HTTP status codes, and Cargo's Git CLI wrapper.

## Control Flow
- `Retry::new` reads the retry budget from `net.retry`, defaulting to 3 retries.
- `Retry::try` runs one attempt and, if the failure looks spurious and budget remains, warns through the shell, increments the retry counter, and returns a sleep duration.
- Sleep duration comes either from a bounded `Retry-After` header parse for HTTP 429/503 or from `next_sleep_ms`, which uses random jitter for the first retry and deterministic growth after that.
- `with_retry` loops until success, terminal failure, or budget exhaustion.

## Dependencies
- Depends on `HttpNotSuccessful`, `GitCliError`, `http_async::Error`, `GlobalContext`, `rand`, and `jiff`.
- Also checks `git2`, `curl`, and a crate-local Git fetch error type for spuriousness.

## Integration Points
- Wraps both blocking and async-flavored network operations as long as they return `CargoResult<T>`.
- Consumes error types defined in `errors.rs` and `network/http_async.rs`.

## Risks
- Spuriousness heuristics are policy decisions and can cause over-retrying or under-retrying.
- `Retry-After` parsing is intentionally limited to HTTP 429 and 503.
- The first retry's randomness can complicate deterministic timing unless the test env var override is used.

## Test/Build Signals
This file has strong local tests covering repeated retry behavior, nested error chains, default backoff schedule, HTTP/2 stream classification, `Retry-After` parsing, and Git CLI spuriousness propagation.
