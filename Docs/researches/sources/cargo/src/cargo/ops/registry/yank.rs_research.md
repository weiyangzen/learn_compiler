# Research: sources/cargo/src/cargo/ops/registry/yank.rs

## Purpose
This file implements `cargo yank` and `cargo yank --undo`. It resolves the target crate/version, authenticates the appropriate registry operation, and calls the registry API.

## Important APIs/Data Structures
- `yank(gctx, krate, version, token, reg_or_index, undo)`: public entrypoint.
- `Operation::{Yank, Unyank}`: auth scope payload for token retrieval.
- `RegistryOrIndex` and shared registry helpers.

## Control Flow
- Determine the crate name either from the explicit argument or from the current workspace package.
- Require that a version be provided; otherwise error immediately.
- Build the correct authorization operation based on `undo`.
- Resolve registry source IDs and construct an authenticated registry client with `force_update = true`.
- Print either `Yank` or `Unyank` status for `name@version`.
- Call `registry.yank` or `registry.unyank` and attach registry-host context on failure.

## Dependencies
- Uses workspace discovery for implicit crate targeting.
- Uses shared registry/auth infrastructure from `ops::registry`.

## Integration Points
- Shares token resolution and registry selection rules with owner/publish/login.
- The command is thin; most complexity lives in source resolution and the registry client.

## Risks
- Implicit package selection from the working directory can mis-target the crate if the user’s cwd is ambiguous.
- The operation is version-specific and refuses to infer a version, which is safer but user-sensitive.

## Test/Build Signals
- Primary runtime signals are the `Yank`/`Unyank` shell status and the explicit “version must be specified” error path.
- Undo and non-undo branches should be validated independently because they carry different auth scopes and API calls.
