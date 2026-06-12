# Research: sources/cargo/src/cargo/util/auth/mod.rs

## Purpose
This file implements Cargo’s registry authentication and credential-provider pipeline. It resolves registry-specific credential configuration, invokes built-in or external credential providers, caches tokens in memory, and formats actionable authorization errors for users.

## Important APIs/Data Structures
- `RegistryConfig` and `RegistryConfigExtended` deserialize credential-related config from `[registries.NAME]` and `[registry]`.
- `credential_provider` computes the ordered provider list for a registry, combining per-registry config, global defaults, aliases, and unstable asymmetric-token behavior.
- `AuthorizationError` and `AuthorizationErrorReason` encode user-facing auth failures.
- `auth_token`, `auth_token_optional`, `login`, and `logout` are the main operational entry points.
- Credential caching uses `GlobalContext::credential_cache()` keyed by `SourceId::canonical_url()`.

## Control Flow
- `registry_credential_config_raw` memoizes configuration lookup by `SourceId`.
- `registry_credential_config_raw_uncached` validates that the source is a remote registry, handles crates.io specially, and tries to discover alternate-registry names by matching canonicalized index URLs from environment variables or config tables.
- `credential_provider` resolves the effective provider chain, emits warnings for ignored `token`/`secret-key` settings, and can hard-fail if authenticated registries require explicit provider configuration.
- `resolve_credential_alias` expands entries from `[credential-alias]` unless they would shadow a built-in provider.
- `credential_action` iterates through candidate providers, constructs `RegistryInfo`, dispatches built-in providers or process-based adapters, and returns the first successful `CredentialResponse`.
- `auth_token_optional` first checks the in-memory token cache with expiration and operation-scope rules, then falls back to `credential_action(Action::Get(...))`, and caches returned tokens based on provider `CacheControl`.
- `auth_token` upgrades a missing-token result into an `AuthorizationError`.
- `login` and `logout` are wrappers around `credential_action` that validate response types.

## Dependencies
- Depends on `cargo_credential` abstractions plus Cargo adapters such as `TokenCredential`, `PasetoCredential`, `CredentialProcessCredential`, and `BasicProcessCredential`.
- Uses `CanonicalUrl`, `IntoUrl`, `GlobalContext`, config parsing utilities, and `SourceId`.
- On supported platforms, integrates with OS-native providers such as Windows Credential Manager, macOS Keychain, or Linux libsecret.

## Integration Points
- Sparse registry auth in `http_remote.rs` calls `auth_token` and surfaces `AuthorizationError` on 401 responses.
- Registry API commands like login/logout/yank/publish rely on the same provider-resolution pipeline.
- Environment variable naming and canonical URL matching are the bridge between user config and runtime auth for unnamed/CLI-specified registries.

## Risks
- Provider precedence is subtle, especially with both token and asymmetric secret-key settings; changes can silently alter which credential is used.
- Canonical URL matching is critical for alternate registries; mismatches can make valid credentials appear missing.
- Built-in provider availability is platform- and unstable-feature-dependent, so fallback behavior must stay consistent.
- Cached tokens may be operation-specific; ignoring `operation_independent` would permit incorrect reuse.

## Test/Build Signals
- The file is rich in warning text and config edge cases, indicating broad unit/integration coverage around provider precedence, env-var discovery, and error formatting.
- Platform-specific providers imply conditional compilation and platform-targeted tests.
- Because registry access depends on this layer, regressions often appear first as failed sparse index reads or broken login/logout commands.
