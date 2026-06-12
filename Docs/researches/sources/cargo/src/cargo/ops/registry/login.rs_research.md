# Research: sources/cargo/src/cargo/ops/registry/login.rs

## Purpose
This file implements `cargo login`. It coordinates registry source selection, optional token intake from CLI or stdin, and delegation to Cargo’s credential/auth subsystem.

## Important APIs/Data Structures
- `registry_login(gctx, token_from_cmdline, reg_or_index, args)`: public entrypoint.
- `RegistryOrIndex` and `get_source_id`: determine which registry credentials are being targeted.
- `auth::login`: final credential persistence hook.
- `AuthorizationError`: special-case error type used to recover a login URL.
- `cargo_credential::LoginOptions` and `Secret`: credential payload types.

## Control Flow
- The function resolves registry source IDs first.
- It then attempts to construct a registry client through `super::registry`.
- On success it synthesizes a `/me` login URL from the registry host.
- On authorization failure it extracts an alternate `login_url` from the error payload instead of failing immediately.
- If the caller did not pass a token and stdin is non-interactive, it reads one line from stdin.
- It builds `LoginOptions` from whichever token source is available and the derived login URL.
- It finally calls `auth::login`, passing through extra provider arguments from `args`.

## Dependencies
- Uses `std::io::IsTerminal` to decide whether stdin should be read.
- Uses registry client creation logic from `ops::registry`.
- Uses the credential/auth abstraction rather than talking to the web API directly.

## Integration Points
- This command is effectively a thin adapter between registry selection and credential-provider storage.
- The error-based login URL recovery lets the credential layer show provider-specific login instructions even when the initial registry access is unauthorized.

## Risks
- Token acquisition order is subtle: command-line wins, then piped stdin, and interactive stdin is intentionally ignored.
- The file depends on `AuthorizationError` downcasting staying stable across the auth layer.
- It assumes `/me` is a reasonable fallback login URL when the registry client is reachable.

## Test/Build Signals
- Runtime behaviors to validate include CLI token precedence, piped-stdin token reading, and login URL derivation on success versus authorization failure.
- There is no direct web API call here; success is defined by `auth::login` completing without error.
