# Research: sources/cargo/credential/cargo-credential/examples/file-provider.rs

## Purpose
Shows how to implement a Cargo credential provider using the shared library, with tokens stored insecurely in a local JSON file. It is a pedagogical example rather than a recommended secure backend.

## Important APIs/Data Structures
Defines `FileCredential` implementing `Credential`, uses `HashMap<String, Secret<String>>` as storage, and calls `cargo_credential::read_token` plus protocol response types such as `CredentialResponse::Get/Login/Logout`.

## Control Flow
`perform` first restricts the provider to crates.io by checking `registry.index_url`. It then loads the JSON credential map, dispatches on `Get`, `Login`, or `Logout`, updates the in-memory map accordingly, writes the file back on login, and returns the appropriate protocol response or `NotFound`/`OperationNotSupported`. Helper methods `read` and `write` serialize the JSON file.

## Dependencies
Uses the `cargo-credential` library, standard filesystem APIs, `serde_json`, and `HashMap`.

## Integration Points
Demonstrates the intended extension surface of the `cargo-credential` crate: implement `Credential`, use `read_token` for login, and hand the implementation to `cargo_credential::main`.

## Risks
The example intentionally stores secrets in plaintext JSON, which is insecure. It also hardcodes support only for the crates.io index URL, so it is illustrative rather than general-purpose.

## Test/Build Signals
This example is compiled and exercised by `tests/examples.rs`, which validates login and subsequent get behavior through the protocol stream.
