# Research: sources/cargo/credential/cargo-credential-libsecret/src/lib.rs

## Purpose
Implements a Linux credential helper that stores Cargo registry tokens in libsecret, while exposing an unsupported stub on non-Linux platforms.

## Important APIs/Data Structures
The Linux module defines C-compatible structs like `GError`, `SecretSchema`, and `SecretSchemaAttribute`, function-pointer types for `secret_password_*_sync`, and the public `LibSecretCredential` wrapper. The helper implements `Credential` for `&LibSecretCredential`.

## Control Flow
`LibSecretCredential::new` dynamically loads `libsecret-1.so.0`. During `perform`, the helper resolves the needed symbols, constructs a schema keyed by the registry URL, and dispatches on `Action`: `Get` looks up a password and returns a session-cached token, `Login` reads a token and stores it with a generated label, and `Logout` clears the matching secret. On non-Linux targets, the public export is `UnsupportedCredential`.

## Dependencies
Uses `cargo-credential` protocol types, `libloading` for runtime symbol lookup, `anyhow::Context`, and direct FFI types from the standard library.

## Integration Points
This code sits between Cargo's credential protocol and the system secret service API exposed by libsecret. It deliberately avoids a static libsecret build dependency by loading symbols at runtime.

## Risks
The FFI layer is the main risk: incorrect signatures, schema layout mismatches, or lifecycle mistakes would be subtle and platform-specific. Error handling depends on interpreting `GError` pointers correctly, and any libsecret ABI drift would be a runtime problem.

## Test/Build Signals
There are no in-file tests. The platform-gated export and the dynamic-load error message are the main indicators of intended runtime behavior.
