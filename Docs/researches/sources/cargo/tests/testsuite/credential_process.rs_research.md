# Research: sources/cargo/tests/testsuite/credential_process.rs

**Purpose**

This file is the end-to-end test suite for Cargo credential providers and credential-process protocol support. It verifies token fetches for registry operations, login/logout flows, provider fallback behavior, protocol-version checks, token caching semantics, provider/env precedence, and warning paths when token-based and provider-based auth overlap.

**Important APIs/Data Structures**

- `get_token_test()` is the core fixture builder. It creates an HTTP test registry requiring auth, wires a credential provider into `.cargo/config.toml`, and returns the project plus registry handle.
- `build_provider(name, response)` compiles a tiny Rust binary that speaks the credential-provider protocol by printing supported versions, reading a JSON request from stdin, echoing it to stderr, and returning a configured JSON response.
- `toml_bin()` converts a built helper binary path into TOML-safe form for config injection.
- The suite uses `RegistryBuilder`, `TestRegistry`, `Package`, `cargo_process`, and direct file edits to stage different auth topologies.

**Control Flow**

The file starts with successful registry operations (`publish`, `yank`, `owner`) that must trigger provider `get` requests. It then covers failures and unsupported operations, login/logout protocol payloads, malformed token output, provider-not-found and url-not-supported fallback cases, multiple-provider ordering, provider-vs-token precedence, token caching policy, protocol-version mismatch, built-in alias shadowing, and stdin token trimming. Many tests assert both Cargo's user-facing stderr and the provider JSON request echoed from helper binaries.

**Dependencies**

- Test harness prelude and `crate::utils::cargo_process`.
- Cargo test support registry, project, manifest, path, and package helpers.
- Standard filesystem access for reading generated credentials files.

**Integration Points**

- Exercises Cargo's auth layer against alternate registries and crates.io replacement flows.
- Covers credential-provider configuration through project config, home config, aliases, built-ins, and env vars.
- Touches publish/install/login/logout/yank/owner command paths and the persisted `credentials.toml` state.

**Risks**

- Protocol changes are high-impact here because the suite checks both version negotiation and exact JSON request/response shapes.
- Token caching semantics depend on `cache`, `expiration`, and `operation_independent`; subtle changes can leak stale credentials or trigger excess provider calls.
- The tests mix provider-side behavior and Cargo-side diagnostics, so failures can come from either half of the protocol.

**Test/Build Signals**

- Primary signals are rich stderr snapshots containing provider JSON requests, Cargo progress messages, warnings, and detailed auth failures.
- `registry_provider_overrides_global` additionally reads `.cargo/credentials.toml` to prove which provider won.
- `basic_provider` checks environment variables visible to the provider binary, confirming Cargo populates registry metadata correctly.
