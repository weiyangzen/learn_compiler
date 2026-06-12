# Research: sources/cargo/src/cargo/util/errors.rs

## Purpose
This file is Cargo's shared utility error layer for the `util` module. It centralizes common result aliases, HTTP failure rendering, CLI exit wrappers, manifest-specific error chaining, and marker wrappers for "already printed", "verbose only", or "internal bug" style failures.

## Important APIs/Data Structures
- `CargoResult<T>` is the local alias for `anyhow::Result<T>`.
- `HttpNotSuccessful { code, url, ip, body, headers }` captures unsuccessful HTTP responses and can be built from a blocking curl handle or an async `http::Response<Vec<u8>>`.
- `VerboseError`, `InternalError`, and `AlreadyPrintedError` are thin wrappers around `anyhow::Error` with different presentation semantics.
- `ManifestError { cause, manifest }` carries a manifest path alongside the underlying failure and exposes `manifest_causes()`.
- `CliError { error: Option<anyhow::Error>, exit_code }` and `GitCliError { inner, is_spurious }` bridge utility errors into command execution behavior.

## Control Flow
- `HttpNotSuccessful::new_from_handle` and `new_from_response` normalize transport-specific data into one structure.
- `HttpNotSuccessful::render` truncates UTF-8 bodies, summarizes non-UTF8 bodies by byte count, and only prints selected diagnostic headers when full display output is requested.
- `ManifestCauses` walks nested `ManifestError` instances via `downcast_ref`, allowing callers to inspect a chain of manifest contexts.
- `From<anyhow::Error>`, `From<clap::Error>`, and `From<std::io::Error>` convert lower-level failures into `CliError` with Cargo-specific exit codes.
- `internal(...)` is a convenience constructor that wraps arbitrary displayable text into `InternalError`.

## Dependencies
- Uses `anyhow` as the general-purpose error carrier.
- Pulls HTTP metadata from `curl::easy::Easy`, `http::Response`, and `crate::util::network::http_async::ResponsePartsExtensions`.
- Uses `super::truncate_with_ellipsis` to keep body rendering bounded.
- Depends on `clap` and standard formatting/path types for CLI-oriented output.

## Integration Points
- `network/retry.rs` classifies `HttpNotSuccessful` and `GitCliError` as potentially spurious for retry purposes.
- The CLI layer can wrap almost any library failure as `CliError`.
- Manifest parsing/loading code can wrap lower-level failures in `ManifestError` and still recover the relevant manifest path.

## Risks
- HTTP body rendering is intentionally lossy: large bodies are truncated and non-UTF8 payloads lose content detail.
- Only `DEBUG_HEADERS` are surfaced in verbose display output, so other useful headers are hidden by design.
- `ManifestCauses` only traverses nested `ManifestError` wrappers; mixed error chains will stop iteration.
- Exit-code selection is policy-heavy here, so changes can alter user-visible shell behavior.

## Test/Build Signals
This file has no local unit tests. Its main build signal is compile-time coupling to the async HTTP response extensions and downstream retry / CLI consumers.
