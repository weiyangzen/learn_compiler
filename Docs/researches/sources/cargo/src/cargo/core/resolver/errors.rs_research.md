# Research: sources/cargo/src/cargo/core/resolver/errors.rs

## Purpose
This module translates resolver failures into high-signal diagnostics. It carries package-path context for activation failures, separates fatal errors from backtrackable conflicts, and synthesizes suggestions from registry state when version or name matching fails.

## Important APIs/Data Structures
- `ResolveError`: wrapper around an `anyhow::Error` plus a `Vec<PackageId>` path from failing package back to the root.
- `ActivateError`: resolver-internal distinction between `Fatal(anyhow::Error)` and `Conflict(PackageId, ConflictReason)`.
- `activation_error`: main formatter for version-selection failures.
- Diagnostic helpers: `alt_versions`, `rejected_versions`, `alt_names`, `describe_path_in_context`, `describe_path`.

## Control Flow
- `activation_error` first captures the dependency path from `ResolverContext.parents`.
- If candidate summaries exist but all conflict, it builds a message describing the dependency path, accepted versions, and each `ConflictReason`:
  - semver conflicts are grouped together;
  - `links` conflicts explain native-library exclusivity;
  - missing/invalid feature-style conflicts suggest similar features or explain `dep:`/required-dependency limitations.
- If no candidates exist, it probes the registry for:
  - rejected versions (yanked/offline/unsupported/invalid index entries),
  - alternative versions that almost match the requirement,
  - alternative package names based on edit distance.
- It appends source descriptions, path context, and offline-mode hints before returning a `ResolveError`.
- `describe_path` formats a bottom-up chain of packages and dependencies for repeated diagnostic reuse.

## Dependencies
- Core types: `Dependency`, `PackageId`, `Registry`, `Summary`.
- Source types: `IndexSummary`, `QueryKind`.
- Resolver types: `ResolverContext`, `ConflictMap`, `ConflictReason`.
- Utilities: edit-distance helpers, `OptVersionReq`, `VersionExt`, `GlobalContext`, `CargoResult`.

## Integration Points
- Used by the dependency resolver whenever candidate activation fails irrecoverably for user-facing reporting.
- Depends on `ResolverContext` parent edges assembled in `context.rs`.
- Consults `Registry` again in diagnostic mode to provide rejected-version and fuzzy-name information.

## Risks
- Diagnostic probing performs additional registry queries synchronously via `block_on`; if source behavior changes, error reporting latency can become significant.
- Message quality depends on `ConflictReason` fidelity from earlier resolver stages.
- The distinction between "no candidates" and "all candidates conflict" is central; mixing them would degrade suggestions substantially.

## Test/Build Signals
- There is no local test module, but the code is rich in formatted `help:`/`note:` output intended for Cargo's resolver tests.
- Error paths include special handling for offline mode, locked versions, prereleases, and vendored/replaced sources, which are strong regression points for integration tests.
