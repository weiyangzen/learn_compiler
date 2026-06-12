# Research: sources/cargo/credential/cargo-credential-macos-keychain/src/lib.rs

## Purpose
Implements a Cargo credential provider backed by the default macOS keychain, with a non-macOS fallback that reports unsupported status.

## Important APIs/Data Structures
The macOS module defines `MacKeychain`, constants `ACCOUNT` and `NOT_FOUND`, and helper `registry(index_url) -> String`. It implements the `Credential` trait using `SecKeychain::default()` and generic-password operations.

## Control Flow
On macOS, `perform` matches on the action. `Get` looks up the generic password and returns `NotFound` for the keychain's item-not-found code. `Login` reads a token and either adds a new generic password entry or updates the existing one. `Logout` looks up the entry and deletes it. Non-macOS builds publicly re-export `UnsupportedCredential`.

## Dependencies
Uses `cargo-credential` protocol types and, on macOS, the `security-framework` crate.

## Integration Points
Bridges Cargo's credential-process protocol to the OS keychain API, using `cargo_credential::read_token` for interactive login input and Cargo's standard response types for protocol output.

## Risks
The code unwraps the default keychain directly, so environmental keychain failures could panic rather than return structured errors. Platform-specific behavior is hidden behind conditional compilation, which is clean but means non-macOS testing cannot exercise the main path.

## Test/Build Signals
There are no dedicated tests here. The conditional export pattern and explicit handling of the macOS not-found error code are the main behavioral signals.
