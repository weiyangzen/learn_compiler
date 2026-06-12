# Research: sources/cargo/src/cargo/ops/registry/info/mod.rs

## Purpose
This file implements `cargo info`. It resolves a package either from the current workspace context or from a registry query, chooses the most relevant package version, and delegates the final rendering to the view layer.

## Important APIs/Data Structures
- `info(spec, gctx, reg_or_index, explicit_registry)`: public entrypoint.
- `find_pkgid_in_ws`: searches workspace members and resolved dependencies for a matching package.
- `find_pkgid_in_summaries`: selects the best registry summary, preferring MSRV-compatible versions.
- `query_summaries`: normalized-name registry query helper.
- `RegistrySourceIds`, `RegistryOrIndex`: source selection inputs from registry support code.
- `IndexSummary`, `PackageIdSpec`, `PartialVersion`: selection primitives.

## Control Flow
- `info` creates `SourceConfigMap` and `PackageRegistry`, then takes the package-cache lock and locks patches.
- It tries to discover the nearest manifest and workspace so it can validate `--locked`/`--frozen`, infer a local package, and extract MSRV.
- If a matching local package exists and no explicit registry was requested, the code prefers the local package source over the default registry.
- It resolves registry/index source IDs, decides whether to keep or discard a locally discovered `PackageId`, then queries registry summaries by normalized crate name.
- It may rewrite the original `PackageIdSpec` to the normalized crate name from the registry.
- If no local package ID survives, it picks one from summaries, preferring MSRV-compatible versions and then the highest version.
- It warns if the user’s requested name is translated, fetches the package from the registry, and passes package plus summaries to `pretty_view`.

## Dependencies
- Uses workspace resolution via `resolve_ws`.
- Uses registry querying through `PackageRegistry`.
- Uses root-manifest discovery from `command_prelude::root_manifest`.
- Uses source-selection helpers from `ops::registry`.

## Integration Points
- Bridges local workspace context and remote registry metadata in a single command.
- Depends on `view.rs` for presentation, so selection logic and display logic are separated cleanly.
- Shares registry source resolution rules with login/publish/search/yank through `ops::registry`.

## Risks
- Command behavior depends heavily on context: the same spec can resolve differently inside and outside a workspace.
- MSRV selection is a heuristic preference, not a full compatibility proof.
- Normalized-name translation can surprise users if alternate spellings or renamed crates are involved.

## Test/Build Signals
- Runtime signals include translation warnings, locked/frozen validation errors, and “could not find” registry errors.
- Successful execution requires both registry queryability and package fetchability, so failures can surface from either phase separately.
