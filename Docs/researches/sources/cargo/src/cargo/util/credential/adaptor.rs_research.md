# Research: sources/cargo/src/cargo/util/credential/adaptor.rs

## Purpose
This file implements a compatibility credential provider that runs an external command and treats its single stdout line as a token, adapting simpler token-producing commands to Cargo's credential provider trait.

## Important APIs/data structures
- `BasicProcessCredential`: zero-state adapter implementing `cargo_credential::Credential`.
- `perform`: supports only `Action::Get`, spawning the configured process and returning `CredentialResponse::Get`.

## Control flow
The first argument is treated as the executable and remaining arguments are passed through after substituting `{index_url}`. The child process receives registry metadata through environment variables, stdout is captured, exactly one line is accepted as the token, exit status is checked, and the token is returned with `CacheControl::Session` and `operation_independent = true`.

## Dependencies
It uses `std::process::Command`, `Stdio`, `Read`, `anyhow::Context`, and several `cargo_credential` types.

## Integration points
This module is one of Cargo's built-in credential providers and is exposed through `credential/mod.rs`.

## Risks
- Only `Get` is supported; other actions hard-fail with `OperationNotSupported`.
- The provider trusts stdout shape strictly; extra lines or noisy output break authentication.
- Child environment and argument substitution include registry URLs, so command provenance matters.

## Test/build signals
No tests appear here. The logic is straightforward process orchestration with explicit error handling around spawn, read, and exit status.
