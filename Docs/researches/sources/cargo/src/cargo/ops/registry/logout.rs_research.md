# Research: sources/cargo/src/cargo/ops/registry/logout.rs

## Purpose
This file implements `cargo logout`. It is a very small adapter that maps registry selection onto credential removal.

## Important APIs/Data Structures
- `registry_logout(gctx, reg_or_index)`: only public function.
- `RegistryOrIndex` and `get_source_id`: registry-selection layer.
- `auth::logout`: credential removal backend.

## Control Flow
- Resolve the target registry source IDs from optional `--registry` or `--index`.
- Pass the original source ID into `auth::logout`.
- Return success or propagate any auth-layer failure.

## Dependencies
- Uses the shared registry source resolver from `ops::registry`.
- Uses the auth subsystem rather than a registry HTTP API.

## Integration Points
- Keeps logout behavior aligned with login/publish/yank by using the same registry targeting rules.
- Uses the original source ID, which matches how credentials are keyed elsewhere in registry operations.

## Risks
- Behavior is entirely dependent on correct source-ID resolution; wrong source selection removes the wrong credential.
- There is no extra confirmation or introspection in this layer.

## Test/Build Signals
- The main signal is whether the resolved credential entry is removed for the expected registry.
- Errors from source resolution or auth removal propagate directly and should be easy to assert in tests.
