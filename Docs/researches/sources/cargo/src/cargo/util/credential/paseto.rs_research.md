# Research: sources/cargo/src/cargo/util/credential/paseto.rs

## Purpose
This file implements a built-in Cargo credential provider that uses asymmetric PASETO/PASERK keys stored in Cargo config to sign registry authentication tokens, including login/logout flows that persist secret keys locally.

## Important APIs/data structures
- Request payload structs `Message` and `Footer`, matching the token body/footer shape.
- `PasetoCredential<'a>` implementing `cargo_credential::Credential`.
- Helper `paserk_public_from_paserk_secret` for validating a secret key and deriving its public key.

## Control flow
`perform` resolves the target registry to a `SourceId`, reads registry credential config through `registry_credential_config_raw`, parses provider args with `clap`, and branches on the action:
- `Get`: load secret key, derive public key and PASERK id, build a message from the requested operation, sign a v3 public token, and return it with cache policy based on whether the operation is read-only.
- `Login`: accept a provided secret or generate a new asymmetric keypair, print the derived public key, and persist the secret key plus optional subject through `context::save_credentials`.
- `Logout`: remove stored secret-key material if present.

## Dependencies
It depends on `GlobalContext`, `SourceId`, registry credential config ops, `context::save_credentials`, `cargo_credential`, `clap`, `pasetors`, `time`, `url`, and `serde_json`.

## Integration points
This provider plugs into Cargo's credential provider framework and into the config/credentials subsystem for storage. It also depends on registry configuration lookup logic in `ops::RegistryCredentialConfig`.

## Risks
- Cryptographic behavior and key parsing are delegated to `pasetors`; version and format assumptions must stay aligned with registry expectations.
- Login prints the public key to stderr/stdout contextually, which is intentional but user-visible.
- Operation-specific token fields must match the server-side RFC interpretation or auth failures will be subtle.

## Test/build signals
No unit tests are present here. Strong signals include typed operation matching, explicit parse/signing contexts, and dedicated validation helper logic for PASERK secrets.
