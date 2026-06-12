# Research: sources/cargo/src/cargo/ops/resolve.rs

## Purpose
This file is Cargo’s high-level dependency resolution orchestration layer. It loads and writes lockfiles, configures registry state, applies patches and replacements, runs the resolver with feature-selection options, and prepares downloaded package sets for later commands.

## Important APIs/Data Structures
- `WorkspaceResolve`: bundles `pkg_set`, full workspace resolve, narrowed resolve, and per-spec resolved features.
- `SpecsAndResolvedFeatures`: pair of package specs and the features activated for them.
- `resolve_ws`: simplest resolve entrypoint.
- `resolve_ws_with_opts`: main configurable resolver API used by build-like commands.
- `resolve_with_previous`: low-level resolve engine wrapper.
- `add_overrides`, `get_resolved_packages`: support APIs.
- Internal helpers of note: `resolve_with_registry`, `register_previous_locks`, `register_patch_entries`, `emit_warnings_of_unused_patches`, `lock_replacements`, `master_branch_git_source`.

## Control Flow
- `resolve_ws` creates a package registry, resolves with lockfile awareness, and fetches the final `PackageSet`.
- `resolve_ws_with_opts` computes feature-unification mode, materializes one or more spec groups, then chooses among three paths:
  1. ignore-lock mode,
  2. normal workspace resolution with optional-deps and lockfile writing,
  3. reduced/ephemeral resolution that reads but may not rewrite the lockfile.
- After obtaining a resolve graph, it downloads only accessible packages for the requested members/targets and computes per-spec resolved features via `FeatureResolver`.
- `resolve_with_previous` is the core engine:
  1. takes the global package-cache lock,
  2. preloads workspace members into the registry,
  3. configures version preferences from CLI unstable flags, Rust version policy, and publish time,
  4. registers `[patch]` entries and gathers package IDs that must not stay locked,
  5. registers previous lockfile entries conservatively while deliberately “poisoning” sources whose manifests changed,
  6. locks patches, constructs root summaries plus `ResolveOpts`,
  7. applies replacements,
  8. invokes `resolver::resolve`,
  9. records used patches, warns on unused patches, and merges metadata from the previous resolve.

## Dependencies
- Deeply tied to Cargo core resolver types, `PackageRegistry`, lockfile I/O, path override loading, and feature-resolution infrastructure.
- Uses cache locking and global-context policy for concurrency and version behavior.
- Uses `RecursivePathSource` for config-based path overrides.

## Integration Points
- This module is central infrastructure for build, tree, fix, fetch, package, and other commands.
- It is the bridge between user-facing feature/target/package options and the low-level resolver.
- Lockfile reading/writing lives outside the raw resolver and is coordinated here.

## Risks
- Conservative-update logic is intentionally subtle. The lock-poisoning path for changed manifests and transitive updates is easy to break with local edits.
- Patch and replacement behavior interacts with historical lockfile compatibility, especially old git default-branch encoding.
- Behavior changes with `require_optional_deps`, feature unification mode, and unstable flags, so regressions can hide in configuration combinations rather than happy paths.

## Test/Build Signals
- Extensive `tracing` spans mark major phases like lock registration and patch registration.
- User-visible warnings include unused patches, unused replacement fields, and lockfile changes.
- Strong regression surfaces include path overrides, patch locking, conservative `cargo update` behavior, and feature-unification outputs.
