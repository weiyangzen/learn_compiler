# Research: sources/cargo/src/cargo/ops/fix/fix_edition.rs

## Purpose
This file implements the unstable `-Zfix-edition` workflow that wraps `cargo fix` and `cargo check` around an edition migration boundary. It is not the generic fixer; it is the orchestration layer for edition-start baselines and edition-end migrations.

## Important APIs/Data Structures
- `fix_edition(gctx, original_ws, opts, fix_edition)`: public entrypoint.
- `FixEdition::{Start, End}`: drives whether the file only validates the starting edition or performs a full migration.
- `EditionFixMode::OverrideSpecific`: injected into `FixOptions` so the downstream fix engine migrates to a concrete edition.
- `replace_edition(packages, to_edition)`: rewrites `Cargo.toml` manifests through `LocalManifest`.
- `toml_edit::{Item, Value, Formatted}`: preserves TOML structure while patching `package.edition` and `cargo-features`.

## Control Flow
- `fix_edition` resolves the selected packages from `opts.compile_opts.spec`.
- It defines a shared `skip_if_not_edition` closure that aborts the workflow if any selected package is not on the expected source edition.
- `FixEdition::Start` only runs `ops::compile` when every selected package is already on the requested edition, which gives crater-like baseline validation.
- `FixEdition::End` first verifies that all packages are on the `initial` edition, then:
  1. switches `FixOptions` into edition-migration mode,
  2. relaxes VCS cleanliness checks,
  3. runs `ops::fix`,
  4. rewrites manifest editions with `replace_edition`,
  5. reloads the workspace,
  6. clears rustfix server state from the compile options,
  7. runs a normal `ops::compile` as post-migration verification.

## Dependencies
- Depends on `cargo::ops::{fix, compile}` for the real work.
- Uses `Workspace`, `Package`, and `Edition` from Cargo core.
- Uses mutable manifest editing via `crate::util::toml_mut::manifest::LocalManifest`.
- Relies on `FixEdition` from feature-gating infrastructure.

## Integration Points
- Called from the broader fix subsystem through `ops::fix_edition`.
- Mutates shared `FixOptions`, so callers must treat `opts` as stateful.
- Writes manifest changes directly to package `Cargo.toml` files.
- Workspace reload is required after manifest mutation so subsequent compilation sees the new edition.

## Risks
- The file assumes all targeted packages migrate in lockstep; mixed-edition selections are skipped rather than partially migrated.
- `replace_edition` updates only manifest fields in place and conditionally appends `unstable-editions`; malformed or highly customized manifests may be sensitive to automated edits.
- Post-fix verification depends on clearing rustfix proxy state correctly; stale proxy configuration would distort the second compile.

## Test/Build Signals
- User-visible shell statuses include `Skipping` and `Updated`, which are direct observability points for command behavior.
- Success is defined by two build phases: fix-time compilation and post-migration compilation.
- Manifest write failures or workspace reload failures abort the migration before the final verification compile.
