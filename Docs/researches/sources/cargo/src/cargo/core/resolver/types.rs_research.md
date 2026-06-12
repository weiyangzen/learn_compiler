# Research: sources/cargo/src/cargo/core/resolver/types.rs

## Purpose

This file defines the shared utility types that support the resolver's search algorithm and behavior selection. It concentrates low-level queueing, ordering, conflict classification, feature-set storage, and progress-reporting primitives so that the main resolver logic in `mod.rs` can stay focused on graph search.

## Important APIs and Data Structures

- `ResolverProgress`: tracks loop iterations and time spent to decide when to print `Resolving dependency graph...` and when to trip debug-time performance assertions.
- `FeaturesSet = Rc<BTreeSet<InternedString>>`: canonical immutable set type used for activated feature collections in caches and dependency frames.
- `ResolveBehavior`: manifest-facing resolver mode enum with variants `V1`, `V2`, and `V3`.
- `ResolveOpts`: per-activation options containing `dev_deps` plus requested features.
- `ActivationsKey` and `SemverCompatibility`: key Cargo uses to enforce "only one semver-compatible version per source/name family" in the active set.
- `DepsFrame`: pending work item for one activated package, with parent summary and remaining sibling dependencies.
- `RemainingDeps`: ordered multiset of pending `DepsFrame`s, prioritizing the most constrained dependency next.
- `DepInfo`: tuple of `(Dependency, Rc<Vec<Summary>>, FeaturesSet)`.
- `ConflictReason` and `ConflictMap`: normalized representation of why a candidate or dependency failed to activate.
- `RcVecIter<T>`: cloneable iterator cursor over `Rc<Vec<T>>`, used heavily in search snapshots/backtracking.

## Control Flow

Most code here supports control flow elsewhere rather than performing resolution directly.

`ResolverProgress::shell_status` is called from the hot loop in `resolver/mod.rs`. It amortizes time checks by only inspecting elapsed time every 1000 ticks, emits human-facing progress only on tty stderr, and enforces aggressive debug assertions on tick count and wall-clock time.

`ResolveBehavior::from_manifest` parses the manifest's `resolver = "1" | "2" | "3"` setting, and `to_manifest` serializes the internal enum back to manifest text.

`ResolveOpts::everything` and `ResolveOpts::new` build the per-root or per-candidate options objects consumed by the main resolver.

`DepsFrame::min_candidates` and the custom `Ord` implementation rank frames by:

- whether they are only being explored for error-message generation,
- then by the smallest number of candidates among remaining sibling dependencies.

`RemainingDeps` wraps an `im_rc::OrdSet` plus a monotonic insertion counter to simulate a multiset. `push` inserts a frame with a timestamp, `pop_most_constrained` removes the best frame, advances its sibling iterator once, then reinserts it if work remains. This provides the resolver's "most constrained first" scheduling heuristic.

`RcVecIter::iter` advances its offset via `inspect`, allowing cheap cloneable cursors that preserve `ExactSizeIterator` properties for shared `Rc<Vec<_>>` payloads.

## Dependencies

- Uses `CliFeatures` and `RequestedFeatures` from `resolver/features.rs`.
- Uses `Dependency`, `PackageId`, `SourceId`, and `Summary` from Cargo core.
- Uses `InternedString` and `GlobalContext` utilities.
- Depends on `semver::Version` shape for `SemverCompatibility` conversion.
- Uses `im_rc::OrdSet` for persistent ordered storage.

## Integration Points

- `ResolveBehavior` feeds directly into `FeatureOpts::new` in `resolver/features.rs`, so behavior mode changes alter feature-resolution semantics.
- `ActivationsKey` is built from `PackageId::as_activations_key()` and consumed in `resolver/mod.rs` to filter semver-compatible duplicate activations.
- `RemainingDeps`, `DepsFrame`, `ConflictReason`, and `RcVecIter` are the backbone of the backtracking algorithm in `resolver/mod.rs`.
- `ResolveOpts` bridges top-level CLI feature intent and per-dependency activation requests.

## Risks

- Queue ordering in `RemainingDeps` is a core heuristic; changes can preserve correctness but significantly degrade performance or alter which conflict path becomes user-visible.
- `ActivationsKey` intentionally omits `SourceId` from hashing for performance while retaining it in equality/ordering; this is correct but subtle.
- `RcVecIter::iter` mutates internal offset as a side effect of iteration, so misuse could cause hard-to-debug skipped work if callers assume a pure iterator.
- Debug assertions in `ResolverProgress` can fail on slower environments unless the `CARGO_TEST_SLOW_CPU_MULTIPLIER` escape hatch is set.

## Test/Build Signals

- The file embeds explicit debug-only runtime guards for Cargo's own resolver-performance tests.
- Comments document why `FeaturesSet` is an `Rc<BTreeSet<_>>` instead of alternatives, which is a direct performance-maintenance signal.
- `ResolveBehavior::from_manifest` produces strict user-facing validation errors for unsupported resolver values.
