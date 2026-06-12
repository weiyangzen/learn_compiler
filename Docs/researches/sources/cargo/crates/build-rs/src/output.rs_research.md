# Research: sources/cargo/crates/build-rs/src/output.rs

## Purpose
This module provides the typed "output" half of the `build-rs` crate. It wraps Cargo build-script directives in validated Rust functions that print correctly formatted `cargo::...` lines to stdout.

## Important APIs/Data Structures
- Core helper `emit(directive, value)` formats and prints `cargo::{directive}={value}`.
- Rebuild directives: `rerun_if_changed`, `rerun_if_env_changed`.
- Linker/output directives: `rustc_link_arg*`, `rustc_link_lib*`, `rustc_link_search*`, `rustc_flags`, `rustc_env`, `rustc_cdylib_link_arg`.
- Conditional-compilation directives: `rustc_cfg`, `rustc_cfg_value`, `rustc_check_cfgs`, `rustc_check_cfg_values`.
- User-facing diagnostics and metadata: `warning`, `error`, `metadata`.
- Validation relies on `ident.rs` for key and binary-name correctness and local string checks for newlines, spaces, and separators.

## Control Flow
- Public functions validate arguments before calling `emit`.
- Directive-specific validation prevents malformed protocol output, for example rejecting non-UTF-8 paths, newline-containing keys, or invalid identifier names.
- Some helpers normalize user inputs into Cargo/rustc syntax, such as `rustc_cfg_value` escaping values and `rustc_check_cfg_values` assembling `cfg(key, values(...))`.

## Dependencies
- Depends on `ident::{is_ascii_ident,is_ident}`.
- Uses only standard formatting and path/OS-string types beyond that.
- Assumes stdout is line-buffered correctly and at a line boundary when directives are emitted.

## Integration Points
- Consumed by external build scripts and by `build-rs-test-lib/build.rs`.
- Complements `input.rs` to cover both sides of Cargo's build-script protocol.
- The root Cargo `build.rs` mirrors several of these directive patterns manually, which shows the kind of behavior this crate is intended to standardize.

## Risks
- The module is intentionally panic-heavy on invalid input; that is safe for build scripts but unsuitable for more error-tolerant consumers.
- Some validation is stricter than raw Cargo text protocol would require, which is good for correctness but can reject edge-case strings callers might expect to pass through.
- Because directives are printed directly, any caller that writes partial stdout lines outside this API can corrupt the protocol stream.

## Test/Build Signals
- End-to-end smoke testing comes from the sibling test crate.
- Failures usually appear as build-script panics or missing downstream compiler behavior when directives are malformed or incomplete.
