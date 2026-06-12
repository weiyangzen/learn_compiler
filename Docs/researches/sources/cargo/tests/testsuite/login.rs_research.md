# Research: sources/cargo/tests/testsuite/login.rs

## Purpose
This file tests `cargo login` credential storage and validation. It covers default versus alternate registries, empty and invalid tokens, truncation/rewrite of `credentials.toml`, stdin versus positional-token input, default registry selection from config, and nightly asymmetric-token flows backed by `cargo:paseto`.

## Important APIs and Data Structures
The local helpers are `credentials_toml()`, `setup_new_credentials[_at]()`, and `check_token(expected, registry)`, which parses `credentials.toml` into a `toml::Table` and inspects either `[registry]` or `[registries.<name>]`. Test fixtures use `cargo_process`, `paths`, `RegistryBuilder`, `registry::init`, `str!`, and `t!` for filesystem setup.

## Control Flow
The suite begins with registry-scoped token writes to prove alternate logins do not clobber default credentials. It then validates rejection of empty stdin and invalid characters, while allowing printable ISO-8859-1 content. The middle tests smoke-test clap argument handling for asymmetric-token options and prove login can recreate `.cargo` when the directory is missing. The tail exercises asymmetric secret-key storage via stdin or generated keys and checks that `registry.default` redirects a bare `cargo login` to the configured alternate registry.

## Dependencies
This file depends on `std::fs`, `std::path::PathBuf`, the testsuite prelude, the testsuite `cargo_process` helper, registry builders, and TOML parsing. The asymmetric cases depend on nightly `asymmetric-token` support and credential-provider integration.

## Integration Points
The tests bind together CLI argument handling, registry index updates, credential-provider execution, filesystem persistence in `~/.cargo/credentials.toml`, and default-registry configuration. The asymmetric cases also validate the schema difference between `token` and `secret-key`/`secret-key-subject`.

## Risks
Credential files are security-sensitive, and this suite locks in both storage layout and validation rules. Small behavior changes, such as trimming tokens differently or changing when Cargo updates the index, can alter stderr snapshots. The asymmetric flow is especially exposed because it depends on provider-specific command invocation and generated key material shape.

## Test/Build Signals
Signals include exact credential-file contents, parsed token presence or absence via `check_token`, status-101 validation failures for empty/invalid tokens, and verbose stderr lines that show provider invocation or successful credential storage. This file is more about persisted state than build output.
