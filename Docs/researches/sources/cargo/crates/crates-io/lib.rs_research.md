# Research: sources/cargo/crates/crates-io/lib.rs

## Purpose
Implements a transport-agnostic client layer for crates.io-compatible registry APIs: publishing, owner management, searching, yanking, token validation, and response/error handling.

## Important APIs/data structures
- `HttpClient` trait: single `request(Request<Vec<u8>>) -> Result<Response<Vec<u8>>, Error>` abstraction for user-supplied transports.
- `Registry<T>`: stores `host`, optional auth token, transport handle, and `auth_required` policy.
- API payload types: `Crate`, `NewCrate`, `NewCrateDependency`, `User`, `Warnings`.
- Error surface: generic `Error<T>` with transport, HTTP, JSON, I/O, UTF-8, structured API, raw code/body, token, and timeout variants.
- Utility functions/types: `is_url_crates_io`, `check_token`, `TokenError`, helper response structs.

## Control flow
- `Registry::new_handle` seeds the client state; `set_token` updates auth later.
- Authenticated methods (`add_owners`, `remove_owners`, `list_owners`, `publish`, `yank`, `unyank`) flow through `req` or custom upload logic.
- `publish` builds the crates.io upload wire format: JSON length + JSON metadata + tarball length + tarball bytes, times the request, and maps long `503 Service Unavailable` responses from crates.io into a specialized `Timeout`.
- `req` builds an HTTP request with JSON headers and optional auth, delegates transport to `HttpClient`, then sends the response to `handle`.
- `handle` decodes body as UTF-8, tries to parse `errors` payloads, records headers, and returns either body text, `Error::Api`, or `Error::Code`.
- `api_url` special-cases `file:///` hosts by inserting `localhost` because `http::Uri` requires an authority.

## Dependencies
- External crates: `http`, `percent-encoding`, `serde`, `serde_json`, `thiserror`, `url`.
- Std: file/seek/read utilities for upload assembly, `Instant` for timeout heuristics.

## Integration points
- Cargo or third-party tools can plug in `curl`, `reqwest`, or other transports by implementing `HttpClient`.
- The upload payload and endpoint paths mirror the Cargo registry web API contract.
- Token validation is designed to stop malformed `Authorization` headers before they hit the transport.

## Risks
- `publish` buffers the entire upload body in memory; large tarballs can be expensive.
- Timeout detection is heuristic and only upgrades specific crates.io `503` responses after roughly 30 seconds.
- `handle` requires UTF-8 response bodies even for non-JSON errors.
- API error parsing assumes crates.io-style `errors[].detail`; incompatible registries fall back to raw body errors.

## Test/build signals
- No inline unit tests in this file.
- Strong build signals come from typed request/response modeling and `thiserror`-based exhaustive error definitions.
