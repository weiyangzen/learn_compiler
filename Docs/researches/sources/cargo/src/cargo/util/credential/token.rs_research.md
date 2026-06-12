# Research: sources/cargo/src/cargo/util/credential/token.rs

## Purpose
This file implements the simplest built-in Cargo credential provider: plaintext registry tokens stored in Cargo config/credentials files.

## Important APIs/data structures
- `TokenCredential<'a> { gctx }`: provider with access to `GlobalContext`.
- `new`: constructor.
- `perform`: handles `Get`, `Login`, and `Logout`.

## Control flow
The provider resolves the registry `SourceId` from `RegistryInfo`, reads existing credential config via `registry_credential_config_raw`, and branches by action:
- `Get`: return the stored token or `NotFound`.
- `Login`: read token input via `cargo_credential::read_token`, strip pasted `cargo login` prefixes, validate crates.io formatting, and persist through `context::save_credentials`.
- `Logout`: remove the stored token, emit shell status, and print a note explaining that server-side revocation is separate.

## Dependencies
It depends on `GlobalContext`, `SourceId`, registry credential config ops, `context::save_credentials`, `cargo_credential`, `url`, `crates_io`, and `anyhow::Context`.

## Integration points
This provider is the default local-token path for Cargo registries and directly exercises the credentials file persistence logic in `context/mod.rs`.

## Risks
- Tokens are stored as plaintext config values, so filesystem permission handling in `save_credentials` is the main local protection.
- Logout only removes local storage; users may wrongly assume server-side revocation happened.

## Test/build signals
No direct tests are defined. The action handling is small and explicit, with registry-ID resolution and validation delegated to shared helpers.
