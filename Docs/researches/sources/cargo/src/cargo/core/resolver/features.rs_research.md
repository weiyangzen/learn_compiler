# Research: sources/cargo/src/cargo/core/resolver/features.rs

## Purpose

This file implements Cargo's newer feature-resolution pass. It runs after the main dependency resolver and computes the exact features and optional dependencies that should be active for each resolved package, with behavior controlled by resolver version and unstable feature flags. Its main goal is to narrow feature activation compared with the legacy global-unification model while preserving compatibility with the already-resolved dependency graph.

## Important APIs and Data Structures

- `ResolvedFeatures`: final output containing `activated_features`, `activated_dependencies`, and the `FeatureOpts` used to interpret them.
- `FeatureOpts`: toggles decoupling for host deps, dev deps, and inactive targets; constructed from workspace resolver behavior plus `-Zfeatures`.
- `FeaturesFor`: partitions feature activation namespaces into `NormalOrDev`, `HostDep`, and `ArtifactDep(CompileTarget)`.
- `RequestedFeatures` and `CliFeatures`: represent feature requests from dependency declarations versus command-line flags.
- `FeatureResolver<'a, 'gctx>`: stateful resolver that traverses the resolved graph and records feature and optional-dependency activation.
- `PackageFeaturesKey`, `ActivateMap`, and `DiffMap`: key/value aliases used to store per-package-per-context feature state.

## Control Flow

`FeatureResolver::resolve` is the public entry point. It derives whether `FeaturesFor` partitioning must be tracked, initializes mutable activation maps, and calls `do_resolve`.

`do_resolve` asks the workspace for selected members and their CLI feature requests, converts those requests into `FeatureValue`s with `fvs_from_requested`, and starts recursive activation with `activate_pkg`. Proc-macro roots may activate both normal and host partitions to preserve correct build behavior.

`activate_pkg` is the core recursive driver. It creates an empty activation slot for the `(PackageId, FeaturesFor)` pair, activates each requested feature via `activate_fv`, then processes dependencies exactly once per package/context using `processed_deps` to avoid redundant recursion and cycles.

`activate_fv` dispatches by `FeatureValue` kind:

- `Feature` goes to `activate_rec`, which inserts the feature into the activated set and recursively expands its feature map from `Resolve::summary(pkg_id)`.
- `Dep` goes to `activate_dependency`, which records the optional dependency as active, replays any deferred weak dependency features, and recurses into the dependency package with features derived from the dependency declaration.
- `DepFeature` goes to `activate_dep_feature`, which optionally defers weak `dep?/feat` requests until the optional dependency becomes active, otherwise activates the dependency and then the dependency-side feature.

Dependency traversal happens through `deps`, which filters edges by target activation, dev-dependency policy, host/build context, proc-macro rules, and artifact-target expansion. Artifact dependencies may produce multiple `FeaturesFor` values for the same logical dependency, causing the same package to be traversed in distinct feature namespaces.

If `compare` is enabled, `compare` checks the new result against legacy `Resolve::features` and panics on mismatch.

## Dependencies

- Uses resolver-layer types from `resolver::Resolve` and `resolver::types::FeaturesSet`.
- Reads package summaries and feature maps through `Resolve::summary`.
- Depends on `Summary`/`FeatureValue` semantics from `core/summary.rs`.
- Consumes dependency metadata such as `DepKind`, optional/default-features flags, proc-macro status, and artifact target settings.
- Uses workspace and compiler-target services (`Workspace`, `RustcTargetData`, `CompileKind`, `CompileTarget`) to evaluate target-specific activation.

## Integration Points

- `FeatureOpts::new` ties feature resolution behavior directly to `ResolveBehavior` from `resolver/types.rs`, so resolver version upgrades change feature semantics here.
- `ResolvedFeatures::activated_features` and `is_dep_activated` are downstream query APIs used by later build/unit planning code to decide what to compile.
- `compare_legacy` bridges this file to legacy feature data stored on `Resolve`, which exists because the old resolver still performs coarse feature unification.
- `FeatureValue::new` and the `Summary` feature map contract define what syntax this resolver can legally expand; this file assumes feature-map validation has already happened.

## Risks

- The module relies on upstream validation and on the `Resolve` graph already omitting invalid dev-dependency edges for transitive dependencies; broken assumptions here can silently skew activation.
- `processed_deps` intentionally skips revisiting dependency lists, so correctness depends on feature additions being handled eagerly through `activate_fv` and not requiring a second dependency scan.
- Proc-macro and artifact-target handling can duplicate builds across host/target partitions; mistakes here create subtle over- or under-unification bugs.
- `compare` panics on mismatches and is only suitable for diagnostic/testing workflows.
- Missing feature-map entries are tolerated in `activate_rec` with a debug log, based on the assumption that only optional-dependency cases reach that path.

## Test/Build Signals

- The file contains explicit compatibility hooks such as `compare_legacy` and `compare`, indicating it is used to validate new feature resolver behavior against legacy output.
- Multiple comments describe assumptions about upstream feature validation and resolver behavior, which are strong maintenance signals that this module is sensitive to contract drift.
- Error paths use `bail!` with user-facing diagnostics for invalid CLI feature syntax, especially around `dep:` and slash-separated dependency features.
