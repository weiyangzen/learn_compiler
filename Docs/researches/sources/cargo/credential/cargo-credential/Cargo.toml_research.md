# Research: sources/cargo/credential/cargo-credential/Cargo.toml

## Purpose
Defines the published `cargo-credential` library that provides the protocol and helper utilities for writing Cargo credential providers.

## Important APIs/Data Structures
The manifest highlights its role as a reusable library by depending on `serde`, `serde_json`, `thiserror`, and `time`, with platform-specific dependencies on `libc` or `windows-sys` for stdio redirection support. Dev-dependency `snapbox` supports example-driven tests.

## Control Flow
Build-time flow compiles a cross-platform library with protocol serialization, error handling, secret-wrapping, and console-stdio helpers.

## Dependencies
Runtime dependencies are `anyhow`, `serde`, `serde_json`, `thiserror`, and `time`, with `libc` on Unix and `windows-sys` console/foundation features on Windows. Dev dependency is `snapbox`.

## Integration Points
This manifest is the foundation for all helper crates in the credential subtree and for external ecosystem providers that implement Cargo's credential-process protocol.

## Risks
As a published library, semver stability matters more here than in most internal tools. The platform-specific dependency surface also means portability issues can arise if low-level console APIs change.

## Test/Build Signals
The manifest's cross-platform conditional dependencies and example-oriented dev dependency strongly signal that the crate owns both the protocol types and the interactive-console integration.
