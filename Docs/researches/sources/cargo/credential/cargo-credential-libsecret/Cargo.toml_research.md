# Research: sources/cargo/credential/cargo-credential-libsecret/Cargo.toml

## Purpose
Defines the published `cargo-credential-libsecret` helper for storing Cargo tokens in GNOME libsecret on Linux.

## Important APIs/Data Structures
The manifest's key features are its dependency on `cargo-credential`, dynamic-loading support via `libloading`, and explicit MSRV annotation in `rust-version`.

## Control Flow
Build-time flow produces a library/helper crate that dynamically loads libsecret at runtime rather than linking it directly.

## Dependencies
Depends on `anyhow`, `cargo-credential`, and `libloading`.

## Integration Points
The dependency set shows this helper is designed to integrate with system libsecret installations without requiring build-time development packages.

## Risks
Dynamic loading reduces compile-time coupling but shifts more failure modes to runtime. Manifest-level MSRV constraints matter because this helper is published independently.

## Test/Build Signals
The explicit `rust-version = "1.95"` and small dependency set are the strongest build signals.
