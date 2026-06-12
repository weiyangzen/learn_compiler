# Research: sources/cargo/crates/build-rs/src/ident.rs

## Purpose
This module centralizes identifier validation for the `build-rs` crate. It enforces protocol-safe naming rules before reading environment variables or emitting Cargo directives.

## Important APIs/Data Structures
- `is_feature_name`: accepts Unicode XID continue characters plus `-`, `+`, and `.`.
- `is_ident`: accepts Rust-like identifiers starting with XID start or `_`, followed by XID continue.
- `is_ascii_ident`: restricts identifiers to ASCII letters, digits, and `_`.
- `is_crate_name`: accepts XID start, `-`, or `_` initially and XID continue or `-` thereafter.

## Control Flow
- Each function is a pure predicate over `&str`.
- `input.rs` and `output.rs` call these helpers before constructing env-var names or Cargo directive payloads.
- Invalid names lead callers to panic with explicit messages rather than emitting malformed protocol strings.

## Dependencies
- Depends on `unicode-ident::{is_xid_start,is_xid_continue}`.
- No filesystem or Cargo runtime dependencies.

## Integration Points
- Shared validation layer for both protocol-reading and protocol-writing halves of the `build-rs` API.
- Shapes which keys and names downstream users are allowed to pass into public functions.

## Risks
- Validation semantics are policy decisions; if Cargo or rustc expands accepted syntax, these checks may become too strict.
- `is_crate_name` and `is_feature_name` intentionally differ from standard Rust identifiers, so misuse of the wrong helper could reject valid protocol inputs.

## Test/Build Signals
- There are no tests in this file itself.
- Its correctness is indirectly exercised whenever public `build-rs` APIs panic or succeed on caller-provided names.
